### 1.1 Understanding Vision-Language-Action (VLA) Models

Vision-Language-Action (VLA) models represent a paradigm shift in robotics, transitioning from isolated, task-specific control pipelines toward unified, multi-modal generative brains. Unlike traditional systems that separate computer vision (perception) from motion planning (execution), a VLA functions as a single end-to-end neural network [1].

---

### 1.2 Input Of VLA

At every time step $t$, the VLA backbone acts as a massive function that takes a structured multi-modal dictionary. If we write this out as a strict data contract, the input features consist of three components:

#### 1.2.1 Visual Observations ($V_t$)

The model receives raw images from multiple camera streams.

* **The Dimensions:** For a standard model like SmolVLA or $\pi_{0.5}$, each camera image is a tensor of shape `[Batch, Channels, Height, Width]`, typically `[1, 3, 256, 256]`.
* **The Views:** * `camera_1 (Base/Third-Person):` Fixed on the workspace. It captures object placement, spatial context, and overall scene layout.
* `camera_2 (Left Wrist):` Mounted on the left end-effector, looking down at the fingers.
* `camera_3 (Right Wrist):` Mounted on the right end-effector.


* **The Math Transformation:** These raw pixel values are mapped through a frozen **SigLIP Vision Encoder**. The encoder breaks each image down into patch embeddings (e.g., $14 \times 14$ grid), transforming raw pixels into a sequence of continuous **visual tokens** that the model can interpret as spatial landscape points.

#### 1.2.2 Proprioceptive Robot State ($S_t$)

The model needs to know where its body is before it can determine where to go.

* **The Dimensions:** Passed as a continuous vector of shape `[Batch, State_Dim]`. For a standard bimanual robot (like your OpenARM setup), this is a **16D vector**:

$$\text{State Vector} = [\underbrace{\theta_1, \theta_2, \theta_3, \theta_4, \theta_5, \theta_6, \theta_7, g_L}_{\text{Left Arm (7 Joints + 1 Gripper)}}, \underbrace{\theta_8, \theta_9, \theta_{10}, \theta_{11}, \theta_{12}, \theta_{13}, \theta_{14}, g_R}_{\text{Right Arm (7 Joints + 1 Gripper)}}]$$


* **The Units:** The joint angles ($\theta$) are represented in continuous **radians**, while the gripper state ($g$) is a continuous scalar from `0.0` (fully closed) to `1.0` (fully open).

#### 1.2.3 Natural Language Prompts ($L$)

The human instruction (e.g., *"pick up the alphabet soup and place it in the basket"*) is passed as a string.

* **The Math Transformation:** This text is processed through a tokenizer (e.g., the Gemma or Llama tokenizer), turning words into discrete sequence integer tokens (shape `[Batch, Sequence_Length]`).

---

### 1.3 Output Of VLA

The network takes these inputs, processes them through cross-attention layers, and passes them to its action head. The format of the output depends heavily on whether you are running an **Autoregressive VLA** or a **Flow-Matching/Diffusion VLA**.

#### 1.3.1 Option A: Autoregressive Token Output (e.g., OpenVLA)

OpenVLA does not output raw floating-point positions. It treats robot movements exactly like text words.

* **Discretization:** OpenVLA takes continuous values from $-1.0$ to $+1.0$ and slices them into **256 discrete "bins"** (tokens).
* **The Output Shape:** It outputs **1 action step at a time**, predicting [7 discrete text-like tokens in a loop](https://huggingface.co/openvla/openvla-7b#:~:text=.github.io%2F-,Uses,pitch%2C%20yaw%2C%20gripper).):

$$\text{Output Tokens} = [t_{\Delta x}, t_{\Delta y}, t_{\Delta z}, t_{\Delta \text{roll}}, t_{\Delta \text{pitch}}, t_{\Delta \text{yaw}}, t_{\text{gripper}}]$$




#### 1.3.2 Option B: Continuous Action Chunks (e.g., $\pi_{0.5}$, SmolVLA)

Instead of predicting one step, these models output an entire temporal trajectory slice all at once.

* **The Output Shape:** A continuous floating-point tensor of shape `[Batch, Chunk_Size, Action_Dim]`. For a bimanual model predicting a 1-second horizon at 30Hz, the shape is `[1, 30, 16]`.
* **The Action Horizon:** This matrix contains 30 continuous command vectors lined up sequentially into the immediate future.

Refer to this [page](https://huggingface.co/spaces/lerobot/robot-folding#real-time-chunking-rtc) for better visuals

---

### 1.4 The Physical Translation: From Math to Motors

When the model finishes inference, you are left with raw values (either decoded from bins or generated via flow-matching noise). This section breaks down exactly how those values target the physical robot hardware.

Depending on the setup of your dataset and VLA, these vectors represent one of two control paradigms:

#### 1.4.1 Paradigm 1: Relative Cartesian Delta Space (End-Effector Control)

This is what models like OpenVLA and basic $\pi_{0.5}$ variants use by default. The numbers represent change ($\Delta$) in position relative to where the hand currently is.

* **The Vector:** `[dx, dy, dz, droll, dpitch, dyaw, gripper]`
* **The Translation Sequence:**
1. The model outputs `dx = +0.02`. This means: *"Move the gripper hand exactly +2 centimeters forward along the global X-axis."*
2. This 3D spatial target is intercepted by your low-level robot operating layer (e.g., MuJoCo's controller or a ROS2 driver).
3. The controller feeds the Cartesian delta into an **Inverse Kinematics (IK) Solver**. The IK solver looks at the robot’s URDF/MJCF file and calculates: *"To push the hand forward by 2cm, motor 1 must rotate +3&deg; , motor 2 must rotate -1.5&deg; , and motor 3 must rotate +8&deg;."*
4. These calculated joint configurations are translated into electrical currents sent to the brushless DC motors.



#### 1.4.2 Paradigm 2: Relative Joint Position Space (Joint Control)

This is the native configuration for LeRobot datasets and models like SmolVLA or fine-tuned $\pi_{0.5}$. The model skips Cartesian calculations entirely and talks directly to the joints, referencing the **initial position at the start of the prediction chunk**.

* **The Vector:** `[d_joint1, d_joint2, ..., d_joint7, gripper]`
* **The Translation Sequence:**
1. The model looks at the current joint angle of the shoulder (e.g., $45.0&deg;$) and outputs a delta value of `+1.5`.
2. The LeRobot post-processor computes the absolute target position:

$$\text{Target Position} = \text{Current Position} + \text{Delta Output} = 45.0^\circ + 1.5^\circ = 46.5^\circ$$


3. This absolute degree command is sent to the motor's local hardware firmware as a position target.
4. A local **PID (Proportional-Integral-Derivative) loop** embedded inside the motor hardware reads the error ($46.5&deg;$ - $45.0&deg;$ = $1.5&deg;$) and pumps an proportional pulse of **voltage** directly into the copper coils of the actuator, turning the joint gear physically until the internal optical encoder reads exactly $46.5&deg;$.

<img width="1563" height="531" alt="image" src="https://github.com/user-attachments/assets/61af384b-38f6-4f79-b2cb-2d735a7921ce" />
Image taken from [Here](https://huggingface.co/spaces/lerobot/robot-folding#model-architecture)

[1] Kim, K., et al. (2024). OpenVLA: An Open-Source Vision-Language-Action Model. arXiv preprint arXiv:2406.09246. (Stanford University, UC Berkeley).
