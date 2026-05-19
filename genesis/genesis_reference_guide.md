# Genesis Simulation Library - AI Agent Reference Guide

> Focus areas: robot simulation, rigid body simulation, MPM/FEM deformable object simulation.
> All file citations are relative to `genesis-world/doc/source/`.

---

## Part 1: Overview & Core Usage

### Genesis Overview

Genesis is a physics platform designed for general-purpose robotics, embodied AI, and physical AI applications. It is simultaneously:
1. **A universal physics engine** rebuilt from the ground up, capable of simulating a wide range of materials and physical phenomena
2. **A lightweight, ultra-fast, pythonic, and user-friendly robotics simulation platform**
3. **A powerful and fast photo-realistic rendering system**
4. **A generative data engine** for automated data generation

**Supported Physics Solvers:**
- **Rigid Body Dynamics**: For articulated robots and rigid objects with contact and collision
- **Material Point Method (MPM)**: For elastic, plastic, granular, and fluidic deformable materials
- **Smooth Particle Hydrodynamics (SPH)**: For liquid and granular flow simulation
- **Finite Element Method (FEM)**: For elastic deformable materials
- **Position-Based Dynamics (PBD)**: For cloth, volumetric deformables, and particles
- **Stable Fluids (SF)**: For eulerian-based gaseous simulation

**Key Features:**
- Cross-platform support (Linux, MacOS, Windows with CPU/CUDA/AMD/Intel/Apple Silicon)
- Scene-level parallelism enabling thousands of parallel environments simultaneously on GPU
- Just-in-time (JIT) kernel compilation with auto-caching for performance
- Multi-physics solver coupling for hybrid simulations
- Interactive viewer with recording and visualization controls
- Photo-realistic ray-tracing renderer via LuisaCompute

---

### Installation

```bash
pip install genesis-world
```

Requirements: Python >=3.10, <3.14. Install PyTorch first. Optional: `splashsurf`/`ParticleMesher` for surface reconstruction, LuisaCompute for ray tracing.

---

### Core Workflow

```python
import numpy as np
import torch
import genesis as gs

# Initialize
gs.init(
    backend=gs.gpu,              # or gs.cpu, gs.cuda, gs.amdgpu, gs.metal
    precision='32',              # '32' for f32, '64' for f64
    seed=None,
    debug=False,
)

# Create Scene
scene = gs.Scene(
    sim_options=gs.options.SimOptions(
        dt=0.01,
        substeps=1,
        gravity=(0, 0, -10.0),
    ),
    rigid_options=gs.options.RigidOptions(dt=0.01),
    mpm_options=gs.options.MPMOptions(
        lower_bound=(-0.5, -1.0, 0.0),
        upper_bound=(0.5, 1.0, 1.0),
    ),
    viewer_options=gs.options.ViewerOptions(
        camera_pos=(3.5, 0.0, 2.5),
        camera_lookat=(0.0, 0.0, 0.5),
        camera_fov=40,
        res=(960, 640),
        max_FPS=60,
    ),
    show_viewer=True,
)

# Add Entities
plane = scene.add_entity(gs.morphs.Plane())

franka = scene.add_entity(
    gs.morphs.MJCF(file='xml/franka_emika_panda/panda.xml', pos=(0, 0, 0)),
)

# MPM deformable object
obj_elastic = scene.add_entity(
    material=gs.materials.MPM.Elastic(),
    morph=gs.morphs.Box(pos=(0.0, -0.5, 0.25), size=(0.2, 0.2, 0.2)),
    surface=gs.surfaces.Default(color=(1.0, 0.4, 0.4), vis_mode='visual'),
)

# Build (single env)
scene.build()
# Or parallel: scene.build(n_envs=20, env_spacing=(1.0, 1.0))

# Setup PD controller gains
jnt_names = ['joint1','joint2','joint3','joint4','joint5','joint6','joint7','finger_joint1','finger_joint2']
dofs_idx = [franka.get_joint(name).dof_idx_local for name in jnt_names]

franka.set_dofs_kp(np.array([4500,4500,3500,3500,2000,2000,2000,100,100]), dofs_idx)
franka.set_dofs_kv(np.array([450,450,350,350,200,200,200,10,10]), dofs_idx)
franka.set_dofs_force_range(
    lower=np.array([-87,-87,-87,-87,-12,-12,-12,-100,-100]),
    upper=np.array([87,87,87,87,12,12,12,100,100]),
    dofs_idx_local=dofs_idx,
)

# Simulation loop
for i in range(1000):
    if i == 0:
        franka.control_dofs_position(np.array([1,1,0,0,0,0,0,0.04,0.04]), dofs_idx)
    elif i == 250:
        franka.control_dofs_velocity(np.array([1.0])[:1], dofs_idx[:1])
        franka.control_dofs_position(np.array([0,0,0,0,0,0,0,0])[1:], dofs_idx[1:])
    elif i == 500:
        franka.control_dofs_force(np.array([0,0,0,0,0,0,0,0,0]), dofs_idx)

    control_force = franka.get_dofs_control_force(dofs_idx)
    actual_force  = franka.get_dofs_force(dofs_idx)
    scene.step()

# Parallel control (requires scene.build(n_envs=B))
B = 20
franka.control_dofs_position(
    torch.tile(torch.tensor([1,1,0,0,0,0,0,0.04,0.04], device=gs.device), (B,1))
)
# Selective env control:
franka.control_dofs_position(
    position=torch.zeros(3, 9, device=gs.device),
    envs_idx=torch.tensor([1, 5, 7], device=gs.device),
)
```

---

### Key Conventions

| Convention | Value |
|------------|-------|
| Coordinate system | Z-up; +X out of screen, +Y left, +Z up |
| Gravity | -Z direction, 9.81 m/s² |
| Quaternion | **(w, x, y, z)** scalar-first / Hamilton convention |
| Euler angles | Scipy extrinsic x-y-z, **degrees** |
| glTF/GLB | Y-up → auto-converted to Z-up |
| STL/OBJ | Use `file_meshes_are_zup` param to specify axis |
| DOF indexing | `entity.get_joint(name).dof_idx_local` = local; `.dof_idx` = global |

---

### Non-Rigid Simulation (MPM/FEM/SPH/PBD)

```python
# --- SPH Liquid ---
scene = gs.Scene(
    sim_options=gs.options.SimOptions(dt=4e-3, substeps=10),
    sph_options=gs.options.SPHOptions(lower_bound=(-0.5,-0.5,0.0), upper_bound=(0.5,0.5,1.0), particle_size=0.01),
)
liquid = scene.add_entity(
    material=gs.materials.SPH.Liquid(mu=0.01, gamma=0.02),
    morph=gs.morphs.Box(pos=(0.0,0.0,0.65), size=(0.4,0.4,0.4)),
    surface=gs.surfaces.Default(color=(0.4,0.8,1.0), vis_mode='particle'),
)
scene.build()
for i in range(1000):
    scene.step()
    particles_pos = liquid.get_particles_pos()

# --- MPM Deformables ---
scene = gs.Scene(
    sim_options=gs.options.SimOptions(dt=4e-3, substeps=10),
    mpm_options=gs.options.MPMOptions(lower_bound=(-0.5,-1.0,0.0), upper_bound=(0.5,1.0,1.0)),
)
scene.add_entity(gs.morphs.Plane())
obj_elastic  = scene.add_entity(material=gs.materials.MPM.Elastic(),
    morph=gs.morphs.Box(pos=(0.0,-0.5,0.25), size=(0.2,0.2,0.2)),
    surface=gs.surfaces.Default(color=(1.0,0.4,0.4), vis_mode='visual'))
obj_liquid   = scene.add_entity(material=gs.materials.MPM.Liquid(),
    morph=gs.morphs.Box(pos=(0.0,0.0,0.25), size=(0.3,0.3,0.3)),
    surface=gs.surfaces.Default(color=(0.3,0.3,1.0), vis_mode='particle'))
obj_plastic  = scene.add_entity(material=gs.materials.MPM.ElastoPlastic(),
    morph=gs.morphs.Sphere(pos=(0.0,0.5,0.35), radius=0.1),
    surface=gs.surfaces.Default(color=(0.4,1.0,0.4), vis_mode='particle'))
# Also available: MPM.Sand(), MPM.Snow(), MPM.Muscle()
scene.build()
for i in range(1000):
    scene.step()

# --- PBD Cloth ---
scene = gs.Scene(sim_options=gs.options.SimOptions(dt=4e-3, substeps=10))
scene.add_entity(gs.morphs.Plane())
cloth = scene.add_entity(
    material=gs.materials.PBD.Cloth(),
    morph=gs.morphs.Mesh(file='meshes/cloth.obj', scale=2.0, pos=(0,0,0.5)),
    surface=gs.surfaces.Default(color=(0.2,0.4,0.8,1.0), vis_mode='visual'),
)
scene.build()
cloth.fix_particles(cloth.find_closest_particle((-1,-1,1.0)))
cloth.fix_particles(cloth.find_closest_particle((1,1,1.0)))
for i in range(1000):
    scene.step()

# --- MPM Muscle (Soft Robot) ---
scene = gs.Scene(
    sim_options=gs.options.SimOptions(dt=5e-4, substeps=10, gravity=(0,0,0)),
    mpm_options=gs.options.MPMOptions(lower_bound=(-1.0,-1.0,-0.2), upper_bound=(1.0,1.0,1.0)),
)
robot = scene.add_entity(
    morph=gs.morphs.Sphere(pos=(0.5,0.2,0.3), radius=0.1),
    material=gs.materials.MPM.Muscle(E=3.0e4, nu=0.45, rho=1000.0, model='neohooken', n_groups=4),
)
scene.build()
for i in range(1000):
    actu = np.array([0.2*(0.5+np.sin(0.01*np.pi*i)), 0.0, 0.0, 0.0])
    robot.set_actuation(actu)
    scene.step()
```

---

### File Reference (Part 1)

| File | Description |
|------|-------------|
| `user_guide/overview/what_is_genesis.md` | Overview: Genesis as a physics platform with multiple solvers |
| `user_guide/overview/installation.md` | Install command, prerequisites, optional tools |
| `user_guide/getting_started/hello_genesis.md` | Basic tutorial: init, scene, entity, simulation loop |
| `user_guide/getting_started/conventions.md` | Z-up coord, (w,x,y,z) quat, degrees euler, axis conventions |
| `user_guide/getting_started/control_your_robot.md` | PD/velocity/force/hybrid control, weld constraints |
| `user_guide/getting_started/parallel_simulation.md` | Scene-level parallelism with `n_envs`, batch control |
| `user_guide/getting_started/beyond_rigid_bodies.md` | SPH liquid, MPM deformable, PBD cloth examples |
| `user_guide/getting_started/soft_robots.md` | MPM/FEM muscle, n_groups actuation, hybrid rigid-soft |
| `user_guide/getting_started/constraints.md` | Weld (6-DOF) and connect (3-DOF) runtime constraints |
| `user_guide/getting_started/config_system.md` | Modular config: SimOptions, solver options, vis, morphs, materials |

---

## Part 2: Robot Control, Sensors & Policy Training

### Inverse Kinematics & Motion Planning

```python
import numpy as np
import genesis as gs

gs.init(backend=gs.gpu)
scene = gs.Scene(sim_options=gs.options.SimOptions(dt=0.01), show_viewer=True)
scene.add_entity(gs.morphs.Plane())
franka = scene.add_entity(gs.morphs.MJCF(file='xml/franka_emika_panda/panda.xml'))
cube   = scene.add_entity(gs.morphs.Box(size=(0.04,0.04,0.04), pos=(0.65,0.0,0.02)))
scene.build()

franka.set_dofs_kp(np.array([4500,4500,3500,3500,2000,2000,2000,100,100]))
franka.set_dofs_kv(np.array([450,450,350,350,200,200,200,10,10]))

end_effector = franka.get_link('hand')

# Single-link IK + motion planning
qpos = franka.inverse_kinematics(
    link=end_effector,
    pos=np.array([0.65, 0.0, 0.25]),
    quat=np.array([0, 1, 0, 0]),    # pointing downward
)
qpos[-2:] = 0.04  # open gripper
path = franka.plan_path(qpos_goal=qpos, num_waypoints=200)
for waypoint in path:
    franka.control_dofs_position(waypoint)
    scene.step()

# Multi-link IK with axis masking
left_finger  = franka.get_link('left_finger')
right_finger = franka.get_link('right_finger')
q = franka.inverse_kinematics_multilink(
    links=[left_finger, right_finger],
    poss=[np.array([0.4,-0.2,0.25]), np.array([0.4,-0.17,0.25])],
    quats=[np.array([0,1,0,0]), np.array([0,1,0,0])],
    rot_mask=[False, False, True],  # only restrict z-axis direction
)
franka.set_dofs_position(q)

# Batched IK for parallel environments
n_envs = 16
scene.build(n_envs=n_envs)
q_batch = franka.inverse_kinematics(
    link=end_effector,
    pos=np.tile(np.array([0.4,-0.2,0.25]), (n_envs,1)),
    quat=np.tile(np.array([0,1,0,0]), (n_envs,1)),
    rot_mask=[False, False, True],
)
franka.set_qpos(q_batch)
```

---

### Sensors

All sensors attach to rigid links via `entity_idx` + `link_idx_local`. Use `history_length` to stack snapshots. `scene.read_sensors()` returns one batched tensor per class.

```python
import genesis as gs
import numpy as np

gs.init(backend=gs.gpu)
scene = gs.Scene()
scene.add_entity(gs.morphs.Plane())
robot = scene.add_entity(gs.morphs.URDF(file="urdf/go2/urdf/go2.urdf"))

# Contact sensor
contact = scene.add_sensor(gs.sensors.Contact(
    entity_idx=robot.idx,
    link_idx_local=robot.get_link("FL_foot").idx_local,
    history_length=4,
    draw_debug=True,
))

# IMU (with noise model)
imu = scene.add_sensor(gs.sensors.IMU(
    entity_idx=robot.idx,
    link_idx_local=robot.get_link("base").idx_local,
    pos_offset=(0.0, 0.0, 0.0),
    acc_noise=(0.01, 0.01, 0.01),
    gyro_noise=(0.01, 0.01, 0.01),
    delay=0.01,
))

# Camera (Rasterizer backend)
camera = scene.add_sensor(gs.sensors.Camera(
    res=(512, 512),
    pos=(3.0, 0.0, 2.0),
    lookat=(0.0, 0.0, 0.5),
    fov=60.0,
))

# Lidar with spherical pattern
lidar = scene.add_sensor(gs.sensors.Lidar(
    pattern=gs.sensors.SphericalPattern(fov=(360.0, 60.0), n_points=(128, 32)),
    entity_idx=robot.idx,
    pos_offset=(0.3, 0.0, 0.1),
    max_range=100.0,
    return_world_frame=True,
))

# Proximity sensor
proximity = scene.add_sensor(gs.sensors.Proximity(
    entity_idx=robot.idx,
    link_idx_local=robot.get_link("FL_foot").idx_local,
    probe_local_pos=((0.0, 0.0, 0.0),),
    max_range=0.5,
))

scene.build(n_envs=16)

for _ in range(1000):
    scene.step()
    contact_data  = contact.read()        # shape (16, 4, 1) with history
    imu_data      = imu.read()            # IMUData(lin_acc, ang_vel, mag)
    rgb, _, _, _  = camera.render(rgb=True)  # (H, W, 3)
    lidar_data    = lidar.read()          # RaycasterData(points, distances)
    prox_data     = proximity.read()      # (16, 1)
    all_data      = scene.read_sensors()  # bulk batched read
```

---

### Terrain Generation

```python
import numpy as np
import genesis as gs
from genesis.utils.terrain import mesh_to_heightfield

gs.init(backend=gs.gpu)

# Mode 1: Custom height map
hf = np.zeros((40, 40), dtype=np.int16)
hf[10:30, 10:30] = 200 * np.hanning(20)[:, None] * np.hanning(20)[None, :]
scene = gs.Scene(show_viewer=True)
terrain = scene.add_entity(morph=gs.morphs.Terrain(
    height_field=hf,
    horizontal_scale=0.25,
    vertical_scale=0.005,
))
scene.build(n_envs=100)

# Mode 2: Procedural sub-terrains
terrain2 = scene.add_entity(morph=gs.morphs.Terrain(
    n_subterrains=(2, 2),
    subterrain_size=(6.0, 6.0),
    horizontal_scale=0.25,
    vertical_scale=0.005,
    subterrain_types=[
        ["flat_terrain", "random_uniform_terrain"],
        ["pyramid_sloped_terrain", "discrete_obstacles_terrain"],
    ],
))

# Mode 3: Mesh → height field
height, xs, ys = mesh_to_heightfield("terrain.obj", spacing=2.0, oversample=3)
terrain3 = scene.add_entity(morph=gs.morphs.Terrain(
    height_field=height,
    horizontal_scale=2.0,
    vertical_scale=1.0,
    pos=np.array([xs.min(), ys.min(), 0.0]),
))
```

---

### Policy Training Best Practices

**Domain Randomization** — apply after `scene.build()`:
- Physics DR (friction, mass, COM): shape `(n_envs, n_links)`
- Control parameter DR (Kp, Kv): per-DOF gains
- Object position & command DR: apply at reset via `envs_idx`

**Efficiency Rules:**
- Pre-allocate all tensors once; reuse buffers with `out=` forms
- Use boolean masks for `envs_idx` (avoid `.nonzero()` GPU sync)
- Read state via zero-copy accessors (`get_pos`, `get_qpos`, `get_dofs_position`)
- Apply commands via batched zero-copy writers
- Reset with `envs_idx=None` (full) or boolean mask + `skip_forward=True`
- Use `scene.read_sensors()` for bulk reads instead of per-sensor calls
- Avoid per-step Python loops over GPU scalars (`.item()`)

---

### Policy Training Examples

```python
import torch
import genesis as gs

# --- Locomotion (Go2 quadruped) ---
class Go2Env:
    def __init__(self, num_envs=64):
        self.num_envs = num_envs
        gs.init(backend=gs.gpu)
        scene = gs.Scene(sim_options=gs.options.SimOptions(dt=0.02))
        scene.add_entity(gs.morphs.Plane())
        go2 = scene.add_entity(gs.morphs.URDF(file='urdf/go2.urdf'))
        scene.build(n_envs=num_envs, env_spacing=(1.5, 1.5))
        self.scene, self.go2 = scene, go2

        motor_names = ['FR_hip_joint','FR_thigh_joint','FR_calf_joint',
                       'FL_hip_joint','FL_thigh_joint','FL_calf_joint',
                       'RR_hip_joint','RR_thigh_joint','RR_calf_joint',
                       'RL_hip_joint','RL_thigh_joint','RL_calf_joint']
        motors_dof = [go2.get_dof(n).idx_local for n in motor_names]
        go2.set_dofs_kp(20.0 * torch.ones((num_envs, 12), device=gs.device), motors_dof)
        go2.set_dofs_kv(0.5  * torch.ones((num_envs, 12), device=gs.device), motors_dof)

        # Pre-allocate buffers
        self.obs_buf    = torch.empty((num_envs, 48), dtype=gs.tc_float, device=gs.device)
        self.reward_buf = torch.zeros((num_envs,),    dtype=gs.tc_float, device=gs.device)
        self.reset_buf  = torch.ones((num_envs,),     dtype=gs.tc_bool,  device=gs.device)

    def step(self, actions):
        actions = torch.clamp(actions, -1, 1)
        target_pos = self.default_pos.clone()
        target_pos[:, :12] += actions * 0.25
        self.go2.control_dofs_position(target_pos)
        self.scene.step()

        lin_vel        = self.go2.get_vel()[:, :2]
        lin_vel_reward = -torch.norm(lin_vel - self.commands[:, :2], dim=-1)
        dof_pos        = self.go2.get_dofs_position()
        base_ang_vel   = self.go2.get_ang()
        self.obs_buf   = torch.cat([base_ang_vel, dof_pos], dim=-1)
        return self.obs_buf, lin_vel_reward, self.reset_buf

# --- Manipulation (Franka, two-stage: RL teacher + IL student) ---
class ManipulationEnv:
    def __init__(self, num_envs=1024):
        gs.init(backend=gs.cuda)
        scene = gs.Scene(
            renderer=gs.renderers.BatchRenderer(use_rasterizer=True),
            sim_options=gs.options.SimOptions(dt=0.01),
        )
        scene.add_entity(gs.morphs.Plane())
        franka = scene.add_entity(gs.morphs.MJCF(file='xml/franka_emika_panda/panda.xml'))
        cube   = scene.add_entity(gs.morphs.Box(size=(0.05,0.05,0.05)))
        cam_l  = scene.add_sensor(gs.sensors.Camera(res=(512,512), pos=(0.3,-0.15,0.5), lookat=(0,0,0), fov=60))
        cam_r  = scene.add_sensor(gs.sensors.Camera(res=(512,512), pos=(0.3, 0.15,0.5), lookat=(0,0,0), fov=60))
        scene.build(n_envs=num_envs)
        self.scene, self.franka, self.cube = scene, franka, cube
        self.cam_l, self.cam_r = cam_l, cam_r

    def step(self, actions):
        ee = self.franka.get_link('hand')
        ee_pos    = self.franka.get_links_pos()[:, ee.idx_local]
        target    = ee_pos + actions[:, :3]
        qpos      = self.franka.inverse_kinematics(link=ee, pos=target, quat=np.array([0,1,0,0]))
        self.franka.control_dofs_position(qpos)
        self.scene.step()
        obj_pos  = self.cube.get_pos()
        ee_now   = self.franka.get_links_pos()[:, ee.idx_local]
        reward   = -torch.norm(ee_now - obj_pos, dim=-1)
        rgb_l, _, _, _ = self.cam_l.render(rgb=True)
        rgb_r, _, _, _ = self.cam_r.render(rgb=True)
        return reward, (rgb_l, rgb_r)
```

---

### File Reference (Part 2)

| File | Description |
|------|-------------|
| `user_guide/getting_started/inverse_kinematics_motion_planning.md` | Basic IK, RRT motion planning, pick-and-place workflow |
| `user_guide/getting_started/advanced_ik.md` | Multi-link IK, rot/pos masking, batched IK for parallel envs |
| `user_guide/getting_started/path_planning.md` | RRT/RRTConnect API, multi-env planning, performance tuning |
| `user_guide/getting_started/sensors/index.md` | Sensor pipeline overview, history tracking, bulk-read API |
| `user_guide/getting_started/sensors/camera_sensors.md` | Rasterizer, Raytracer, Madrona BatchRenderer for RGB/depth/seg |
| `user_guide/getting_started/sensors/contact_and_tactile.md` | Contact boolean, ContactForce, KinematicContactProbe, ElastomerDisplacement |
| `user_guide/getting_started/sensors/imu.md` | IMU with lin_acc/ang_vel/mag, noise/drift/delay/misalignment |
| `user_guide/getting_started/sensors/raycaster.md` | Lidar and DepthCamera with Spherical/DepthCamera/Grid patterns |
| `user_guide/getting_started/sensors/proximity.md` | Nearest-distance probes to tracked mesh surfaces |
| `user_guide/getting_started/terrain.md` | Height-field terrain: custom maps, procedural sub-terrains, mesh conversion |
| `user_guide/getting_started/policy_training/best_practices/domain_randomization.md` | Physics, control, object, command randomization patterns |
| `user_guide/getting_started/policy_training/best_practices/efficient_environment.md` | GPU-sync-free design: buffer pre-allocation, boolean masks, zero-copy |
| `user_guide/getting_started/policy_training/examples/locomotion.md` | Go2 quadruped PPO, 50Hz control, velocity tracking, sim-to-real |
| `user_guide/getting_started/policy_training/examples/manipulation.md` | Franka two-stage: RL teacher + IL student on stereo vision |

---

## Part 3: Advanced Topics

### Core Concepts

**Entity-Link-Joint-Geom Hierarchy:**
- **Entity**: Top-level object defined by Morph + Material + Surface
- **Link**: Rigid body in a kinematic tree (parent-child)
- **Joint**: Connection between links; 1-DOF (revolute/prismatic) or multi-DOF (free, ball)
- **Geom**: Collision primitive attached to a link (box, sphere, mesh)

**Data field naming convention:**
- `*_state`: Dynamic variables updated each substep (pos, vel, forces), gradient-eligible
- `*_info`: Static properties (mass, inertia, material params)
- `*_render`: Visualization-only

**Local vs Global indexing:**
- Local: user-facing (`entity.dof_start`, link/joint index within entity)
- Global: GPU solver fields spanning all entities; auto-converted via offsets

**Scene Lifecycle:**
1. **Build Phase** (`scene.build()`): solvers initialize, collision structures built, state allocated
2. **Runtime** (`scene.step()`): substep loop → coupler preprocess → solver advance → coupling → post-process
3. **State**: `scene.get_state()` for snapshot, `scene.reset(state=...)` for episode reset

---

### Rigid Body Collision

**Three-stage pipeline:**
1. **AABB Update**: World-space bounding boxes per geometry every frame
2. **Broad Phase (SAP)**: N log N sweep-and-prune on X-axis; filters: same-link, `contype`/`conaffinity` bitmasks, hibernation
3. **Narrow Phase**: MPR (default) or GJK+EPA (`use_gjk_collision=True`); SDF vertex sampling for non-convex; terrain multi-contact

**Constraint Solver Options:**

| Type | DOF Removed | Notes |
|------|-------------|-------|
| Contact (friction pyramid) | 3 | 4 constraints per pair, Coulomb friction cone |
| Joint limits | 1 | Inequality activation, ref acceleration restores |
| Connect | 3 | Ball-socket: shared world position |
| Weld | 6 | Full 6-DOF frame coincidence |

**Solver types:**
- **PCG** (Projected Conjugate Gradient): Memory-friendly for large scenes (>100 DOFs)
- **Newton-Cholesky**: Builds exact Hessian; 2-3 step convergence; best for <100 DOFs

```python
import genesis as gs

scene = gs.Scene(
    sim_options=gs.options.SimOptions(dt=0.01, gravity=(0,0,-9.8)),
    rigid_options=gs.options.RigidOptions(
        use_gjk_collision=False,      # MPR by default
        enable_self_collision=True,
    ),
)
box = scene.add_entity(
    morph=gs.morphs.Box(size=(0.1,0.1,0.1), pos=(0,0,0.2)),
    material=gs.materials.Rigid(rho=1000),
)
ground = scene.add_entity(
    morph=gs.morphs.Box(size=(1,1,0.1), pos=(0,0,-0.05)),
    material=gs.materials.Rigid(is_fixed=True),
)
scene.build()
scene.step()
```

---

### Non-Rigid Models (MPM/FEM/PBD)

**MPM update cycle (APIC):** P2G (particles→grid) → Grid Solve (gravity/BC) → G2P (grid→particles) → Polar-SVD (update F)
- State: `{pos, vel, C (affine matrix), F (deformation gradient), Jp (volume ratio), actu}`

**FEM:** Implicit backward Euler, Newton-Raphson with PCG linear solve; line-search guarantees energy decrease
- State: `{pos, vel, active}`

**PBD (XPBD):** Predict → Project constraints (Lagrange multiplier) → Update velocities
- Compliance: `α = compliance / dt²`

**When to use each solver:**

| Solver | Best For | Key Advantage |
|--------|----------|---------------|
| Rigid | Robots, hard objects | Fast, accurate articulation |
| MPM | Sand, snow, mud, elastic solids | Unified continuum, handles phase transitions |
| FEM | Soft tissue, rubber, grasping | High accuracy, implicit integration for stiff |
| PBD | Cloth, hair, rods | Real-time, stable at large timesteps |
| SPH | Water, splashing | Natural incompressibility |

---

### Solvers & Coupling

**Coupler orchestration per substep:**
1. `coupler.preprocess(f)` — surfacing (e.g., CPIC)
2. `solver.substep_pre_coupling(f)` — advance each solver independently
3. `coupler.couple(f)` — momentum exchange between solvers
4. `solver.substep_post_coupling(f)` — post-processing

**Impulse-based collision response:** Signed-distance weighted; normal impulse (restitution) + tangential impulse (Coulomb friction); Newton's 3rd law applied back to rigid body.

**Supported coupling pairs:**

| Pair | Mechanism |
|------|-----------|
| MPM ↔ Rigid | Grid node impulses (CPIC) — bidirectional |
| FEM ↔ Rigid | Surface vertex collisions |
| SPH ↔ Rigid | Pressure-based with normal handling |
| PBD ↔ Rigid | Positional correction + velocity projection |
| MPM ↔ SPH | Average SPH velocities within MPM cell |

---

### Couplers (IPC/SAP)

```python
# --- IPC Coupler (cloth, high deformation, grasping) ---
scene = gs.Scene(
    sim_options=gs.options.SimOptions(dt=0.01, gravity=(0,0,-9.8)),
    coupler_options=gs.options.IPCCouplerOptions(
        dt=0.01,
        gravity=(0,0,-9.8),
        contact_d_hat=0.001,
        contact_friction_mu=0.5,
        ipc_constraint_strength=(100, 100),
        two_way_coupling=True,
        IPC_self_contact=False,
    ),
)
cloth = scene.add_entity(
    morph=gs.morphs.Mesh(file="cloth.obj"),
    material=gs.materials.FEM.Cloth(E=10e5, nu=0.499, rho=200, thickness=0.001, bending_stiffness=50.0),
)
franka = scene.add_entity(gs.morphs.MJCF(file="panda.xml"))
# Only fingertips participate in IPC
scene.sim.coupler.set_ipc_link_filter(entity=franka, link_names=["left_finger","right_finger"])

# --- SAP Coupler (rigid-FEM manipulation, requires 64-bit) ---
gs.init(backend=gs.gpu, precision="64")
scene2 = gs.Scene(
    sim_options=gs.options.SimOptions(dt=1/60, substeps=2),
    fem_options=gs.options.FEMOptions(use_implicit_solver=True),
    coupler_options=gs.options.SAPCouplerOptions(
        n_sap_iterations=5,
        n_pcg_iterations=100,
        hydroelastic_stiffness=1e8,
        point_contact_stiffness=1e8,
        enable_rigid_fem_contact=True,
    ),
)
franka2 = scene2.add_entity(gs.morphs.MJCF(file="panda.xml"))
sphere  = scene2.add_entity(
    morph=gs.morphs.Sphere(radius=0.02, pos=(0.65,0.0,0.02)),
    material=gs.materials.FEM.Elastic(model="linear_corotated", E=1e5, nu=0.4),
)
scene2.build()
```

**Coupler selection guide:**

| Coupler | Best For | Notes |
|---------|----------|-------|
| IPC | Cloth, high deformation, grasping | Requires libuipc; smooth contact; differentiable |
| SAP | Rigid-FEM manipulation | 64-bit required; high accuracy; no gradients |
| Legacy | Rigid-MPM/SPH, multi-particle | Lower overhead; differentiable |

---

### Multi-GPU & Performance

```python
# Multi-GPU with multiprocessing
import os, multiprocessing

def run_simulation(gpu_id):
    os.environ["CUDA_VISIBLE_DEVICES"] = str(gpu_id)
    os.environ["QD_VISIBLE_DEVICE"]    = str(gpu_id)
    os.environ["EGL_DEVICE_ID"]        = str(gpu_id)
    import genesis as gs
    gs.init(backend=gs.gpu)
    # ... simulation code ...

for i in range(4):
    multiprocessing.Process(target=run_simulation, args=(i,)).start()

# DDP distributed training
# torchrun --standalone --nnodes=1 --nproc_per_node=4 train.py
import torch.distributed as dist
local_rank = int(os.environ.get("LOCAL_RANK", 0))
os.environ["CUDA_VISIBLE_DEVICES"] = str(local_rank)
os.environ["QD_VISIBLE_DEVICE"]    = str(local_rank)
gs.init(backend=gs.gpu, seed=local_rank)
dist.init_process_group(backend="nccl", init_method="env://")

# Checkpointing
scene.save_checkpoint("checkpoint.pkl")
scene2.load_checkpoint("checkpoint.pkl")

# Episode reset pattern
init_state = scene.get_state()
for episode in range(num_episodes):
    scene.reset(state=init_state)
    for step in range(episode_length):
        scene.step()
        if done.any():
            done_envs = torch.where(done)[0].tolist()
            scene.reset(state=init_state, envs_idx=done_envs)
```

**State contents per solver:**

| Solver | Saved Variables |
|--------|-----------------|
| Rigid | `qpos`, `dofs_vel`, `links_pos`, `links_quat` |
| MPM | `pos`, `vel`, `C`, `F`, `Jp`, `active` |
| FEM | `pos`, `vel`, `active` |
| SPH | `pos`, `vel`, `active` |
| PBD | `pos`, `vel`, `free` |

---

### File Reference (Part 3)

| File | Description |
|------|-------------|
| `user_guide/advanced_topics/concepts.md` | Entity-link-joint hierarchy, data indexing, scene lifecycle |
| `user_guide/advanced_topics/rigid_collision/collision_contacts_forces.md` | AABB, SAP broad phase, MPR/GJK/SDF narrow phase |
| `user_guide/advanced_topics/rigid_collision/rigid_constraint_model.md` | Quadratic penalty, friction pyramid, PCG/Newton solvers |
| `user_guide/advanced_topics/nonrigid_models.md` | MPM (APIC), FEM (implicit), PBD (XPBD), SPH physics |
| `user_guide/advanced_topics/solvers_and_coupling.md` | Coupler architecture, impulse-based collision, solver pairs |
| `user_guide/advanced_topics/couplers/ipc_coupler.md` | IPC: barrier contact, cloth, grasping with finger filter |
| `user_guide/advanced_topics/couplers/sap_coupler.md` | SAP: 64-bit, FEM implicit, hydroelastic stiffness |
| `user_guide/advanced_topics/checkpoints.md` | Save/load state, episode resets, selective env reset |
| `user_guide/advanced_topics/multi_gpu.md` | Multiprocessing per GPU, DDP, env vars |
| `user_guide/advanced_topics/mesh_processing.md` | Mesh loading, decimation, COACD convex decomp, tetrahedralization |
| `user_guide/advanced_topics/naming_and_variables.md` | `*_state`/`*_info`/`*_render` naming, per-solver variable specs |

---

## Part 4: Scene & Engine API

### gs.Scene

Main simulation container managing entities, solvers, and physics state.

```python
scene = gs.Scene(
    rigid_options=gs.options.RigidOptions(...),
    mpm_options=gs.options.MPMOptions(...),
    fem_options=gs.options.FEMOptions(...),
    pbd_options=gs.options.PBDOptions(...),
    sph_options=gs.options.SPHOptions(...),
    coupler_options=gs.options.IPCCouplerOptions(...),  # or SAPCouplerOptions
    sim_options=gs.options.SimOptions(...),
)
```

**Key Methods:**
```
add_entity(morph, material=None, surface=None, ...) -> Entity
  Add entity to scene

build(n_envs=1, env_spacing=(1.0, 1.0)) -> None
  Compile scene; enables parallel environments

step() -> None
  Advance by one timestep (all substeps)

get_state() -> SceneState
  Capture full scene state

set_state(state: SceneState) -> None
  Restore to a previous state

reset(state=None, envs_idx=None) -> None
  Reset all or specific environments
```

---

### Simulation Options

```python
# Global options
gs.options.SimOptions(
    dt=1e-3,                 # Global timestep (seconds)
    gravity=(0,0,-9.81),     # Gravity vector
    substeps=1,              # Internal solver substeps per step()
    requires_grad=False,     # Enable autodiff through physics
)

# Rigid solver options
gs.options.RigidOptions(
    enable_collision=True,
    enable_joint_limit=True,
    constraint_solver=gs.constraint_solver.Newton,  # or CG
    max_contact_per_geom=4,
    use_gjk_collision=False,  # MPR by default
    enable_self_collision=False,
)

# MPM solver options
gs.options.MPMOptions(
    lower_bound=(-0.5, -0.5, 0.0),   # Grid domain min corner (REQUIRED)
    upper_bound=(0.5, 0.5, 1.0),     # Grid domain max corner (REQUIRED)
    grid_density=64,                  # Cells per unit
    particle_size=0.01,               # Particle spacing (auto if None)
    dt=1e-4,                          # MPM internal timestep
)

# FEM solver options
gs.options.FEMOptions(
    dt=1e-3,
    damping=0.0,        # Rayleigh damping coefficient
    iterations=10,
    use_implicit_solver=True,  # Required for SAP coupler
)

# PBD solver options
gs.options.PBDOptions(
    iterations=10,
    damping=0.99,
)

# SPH solver options
gs.options.SPHOptions(
    lower_bound=(-0.5,-0.5,0.0),
    upper_bound=(0.5,0.5,1.0),
    particle_size=0.02,
    dt=1e-4,
)

# Coupler options
gs.options.IPCCouplerOptions(d_hat=0.001, contact_friction_mu=0.5, ...)
gs.options.SAPCouplerOptions(hydroelastic_stiffness=1e8, ...)
```

---

### State Management

```python
# Capture / restore state
state = scene.get_state()
scene.set_state(state)

# Reset patterns
scene.reset()                          # all environments
scene.reset(state=init_state)          # all envs to saved state
scene.reset(envs_idx=[0,2,5])          # selective by index
scene.reset(state=init_state, envs_idx=done_mask)  # selective + state

# Parallel state access (n_envs > 1)
scene.build(n_envs=16)
positions = entity.get_qpos()                           # (16, n_dofs)
positions = entity.get_qpos(envs_idx=[0, 5, 10])       # (3, n_dofs)

# Differentiable simulation
scene = gs.Scene(sim_options=gs.options.SimOptions(requires_grad=True))
# ... setup ...
scene.step()
loss = compute_loss(robot.get_pos())
loss.backward()
```

---

### Solvers (accessed via `scene.sim.*_solver`)

```
scene.sim.rigid_solver   # RigidSolver: articulated bodies, collision
scene.sim.mpm_solver     # MPMSolver: continuum particle simulation
scene.sim.fem_solver     # FEMSolver: tetrahedral deformable solids
scene.sim.pbd_solver     # PBDSolver: constraint-based cloth/soft
scene.sim.sph_solver     # SPHSolver: particle fluids
scene.sim.tool_solver    # ToolSolver: kinematic tools/end-effectors
scene.sim.coupler        # Coupler: multi-physics interactions
```

---

### File Reference (Part 4)

| File | Description |
|------|-------------|
| `api_reference/scene/scene.md` | Scene class: entity management, build, step |
| `api_reference/scene/simulator.md` | Simulator: direct solver access |
| `api_reference/scene/force_field.md` | External force field definitions |
| `api_reference/engine/solvers/rigid_solver.md` | RigidSolver: rigid body dynamics |
| `api_reference/engine/solvers/mpm_solver.md` | MPMSolver: continuum MPM simulation |
| `api_reference/engine/solvers/fem_solver.md` | FEMSolver: FEM deformable solids |
| `api_reference/engine/solvers/pbd_solver.md` | PBDSolver: PBD cloth/soft bodies |
| `api_reference/engine/solvers/sph_solver.md` | SPHSolver: particle fluids |
| `api_reference/engine/couplers/ipc_coupler.md` | IPCCoupler: barrier-based contact |
| `api_reference/engine/couplers/sap_coupler.md` | SAPCoupler: rigid-FEM hydroelastic contact |
| `api_reference/engine/states/index.md` | State management and serialization |
| `api_reference/options/simulator_coupler_and_solver_options/sim_options.md` | SimOptions: dt, gravity, substeps, requires_grad |
| `api_reference/options/simulator_coupler_and_solver_options/rigid_options.md` | RigidOptions: collision, constraints, solvers |
| `api_reference/options/simulator_coupler_and_solver_options/mpm_options.md` | MPMOptions: grid bounds, density, particle size |
| `api_reference/options/simulator_coupler_and_solver_options/fem_options.md` | FEMOptions: damping, implicit solver |
| `api_reference/options/simulator_coupler_and_solver_options/coupler_options.md` | IPC/SAP coupler configuration |

---

## Part 5: Entity APIs

### RigidEntity

**State (root link):**
```
get_pos(envs_idx=None) -> Tensor (n_envs, 3)
set_pos(pos, envs_idx=None, zero_velocity=False, relative=False)
get_quat(envs_idx=None) -> Tensor (n_envs, 4)          # (w,x,y,z)
set_quat(quat, envs_idx=None, zero_velocity=False)
get_vel(envs_idx=None) -> Tensor (n_envs, 3)
get_ang(envs_idx=None) -> Tensor (n_envs, 3)
get_state() -> RigidEntityState
```

**DOF / Joint control:**
```
get_dofs_position(dofs_idx_local=None, envs_idx=None) -> Tensor (n_envs, n_dofs)
set_dofs_position(position, dofs_idx_local=None, envs_idx=None, zero_velocity=False, skip_forward=False)
get_dofs_velocity(dofs_idx_local=None, envs_idx=None) -> Tensor (n_envs, n_dofs)
set_dofs_velocity(velocity, dofs_idx_local=None, envs_idx=None)
get_dofs_force(dofs_idx_local=None, envs_idx=None) -> Tensor (n_envs, n_dofs)
control_dofs_position(position, dofs_idx_local=None, envs_idx=None, kp=None, kv=None)
control_dofs_velocity(velocity, dofs_idx_local=None, envs_idx=None, kv=None)
control_dofs_force(force, dofs_idx_local=None, envs_idx=None)
control_dofs_position_velocity(position, velocity, dofs_idx_local=None, envs_idx=None)
set_dofs_kp(kp, dofs_idx_local=None, envs_idx=None)
set_dofs_kv(kv, dofs_idx_local=None, envs_idx=None)
set_dofs_force_range(lower, upper, dofs_idx_local=None, envs_idx=None)
get_dofs_control_force(dofs_idx_local=None, envs_idx=None) -> Tensor
```

**Links:**
```
get_links_pos(links_idx_local=None, envs_idx=None) -> Tensor (n_envs, n_links, 3)
get_links_quat(links_idx_local=None, envs_idx=None) -> Tensor (n_envs, n_links, 4)
get_links_vel(links_idx_local=None, envs_idx=None) -> Tensor (n_envs, n_links, 3)
get_links_ang(links_idx_local=None, envs_idx=None) -> Tensor (n_envs, n_links, 3)
```

**IK:**
```
inverse_kinematics(link, local_point=None, target_pos=None, target_quat=None,
                   tol_pos=1e-4, tol_quat=1e-4, max_iter=50) -> (Tensor, bool)
inverse_kinematics_multilink(links, poss, quats, rot_mask=None, pos_mask=None)
plan_path(qpos_goal, planner="RRTConnect", num_waypoints=300, smooth_path=True)
get_jacobian(link, local_point=None) -> Tensor
```

**Info:**
```
get_joint(name=None, uid=None) -> RigidJoint
get_link(name=None, uid=None) -> RigidLink
n_dofs: int       # total degrees of freedom
n_links: int      # total links
n_joints: int     # total joints
n_geoms: int      # total collision geometries
get_AABB(envs_idx=None) -> Tensor (n_envs, 2, 3)  # [min, max]
```

---

### RigidJoint & RigidLink

**RigidJoint:**
```
name: str                     # Joint name
idx: int                      # Global solver index
idx_local: int                # Local entity index
dof_idx_local: int            # Primary DOF index (single-DOF joints)
dofs_idx_local: List[int]     # All DOF indices
type: JOINT_TYPE              # FIXED, FREE, REVOLUTE, PRISMATIC, BALL, ...
n_dofs: int
get_anchor_pos() -> Tensor
get_anchor_axis() -> Tensor
```

**RigidLink:**
```
name: str
idx: int
idx_local: int
inertial_mass: float
inertial_pos: ndarray         # COM local frame
inertial_i: ndarray           # Inertia tensor (3×3)
is_fixed: bool
get_pos(envs_idx=None) -> Tensor (n_envs, 3)
get_quat(envs_idx=None) -> Tensor (n_envs, 4)
get_vel(envs_idx=None) -> Tensor (n_envs, 3)
get_ang(envs_idx=None) -> Tensor (n_envs, 3)
get_mass() -> Tensor
set_mass(mass) -> None
set_friction(friction) -> None
```

---

### MPMEntity

```
# State
get_state() -> MPMEntityState  # (n_envs, n_particles, *)
get_particles_pos(envs_idx=None) -> Tensor (n_envs, n_particles, 3)
set_particles_pos(poss, particles_idx_local=None, envs_idx=None)
get_particles_vel(envs_idx=None) -> Tensor (n_envs, n_particles, 3)
set_particles_vel(vels, particles_idx_local=None, envs_idx=None)
get_particles_active(envs_idx=None) -> Tensor (n_envs, n_particles)

# Muscle control (MPM.Muscle only)
set_actuation(actus, envs_idx=None)          # shape (n_groups,) or (n_envs, n_groups)
set_muscle_group(muscle_group)               # shape (n_particles,) int
set_muscle_direction(muscle_direction)       # shape (n_particles, 3)
get_muscle_group() -> Tensor

# Constraints
set_particle_constraints(particles_mask, link_idx, stiffness)
remove_particle_constraints(particles_mask=None)
get_particles_in_bbox(bbox_min, bbox_max) -> bool Tensor

# Properties
n_particles: int
particle_size: float
```

---

### FEMEntity

```
# State
get_state() -> FEMEntityState  # (n_envs, n_vertices, *)
set_position(pos)              # (3,), (n_verts,3), or (n_envs,n_verts,3)
set_velocity(vel)

# Muscle control (FEM.Muscle only)
set_actuation(actu, envs_idx=None)      # (n_groups,) or (n_envs, n_groups)
set_muscle_group(muscle_group)          # (n_elements,) int
set_muscle_direction(muscle_direction)  # (n_elements, 3)

# Constraints
set_vertex_constraints(verts_idx_local, target_poss=None, link=None,
                        is_soft_constraint=False, stiffness=0)
remove_vertex_constraints(verts_idx_local=None, envs_idx=None)
update_constraint_targets(verts_idx_local, target_poss, envs_idx=None)

# Properties
n_vertices: int
n_elements: int   # tetrahedra (or triangles for cloth)
n_surfaces: int
```

---

### HybridEntity & DroneEntity

**HybridEntity** — rigid skeleton + MPM soft skin, fully coupled:
```
part_rigid: RigidEntity   # rigid sub-entity
part_soft: MPMEntity      # soft sub-entity
# All RigidEntity DOF/control methods delegated to part_rigid
```

**DroneEntity** — RigidEntity specialization for quadrotors:
```
set_propellers_rpm(rpm)     # (n_propellers,) or (n_envs, n_propellers)
n_propellers: int
KF: float    # thrust coefficient
KM: float    # moment coefficient
```

**Emitter** — particle emission for MPM/PBD:
```
emit(droplet_shape, droplet_size, pos, direction, speed, ...)
  # droplet_shape: "circle", "sphere", "square", "rectangle"
emit_omni(source_radius, pos, speed, particle_size)
reset()
```

---

### File Reference (Part 5)

| File | Description |
|------|-------------|
| `api_reference/entity/rigid_entity/rigid_entity.md` | RigidEntity: multi-body dynamics, DOF control, IK |
| `api_reference/entity/rigid_entity/rigid_joint.md` | RigidJoint: name, type, DOF indices, anchor queries |
| `api_reference/entity/rigid_entity/rigid_link.md` | RigidLink: mass, COM, inertia, collision geoms |
| `api_reference/entity/rigid_entity/rigid_geom.md` | RigidGeom: collision geometry, RigidVisGeom for rendering |
| `api_reference/entity/mpm_entity.md` | MPMEntity: particle state, muscle actuation, constraints |
| `api_reference/entity/fem_entity.md` | FEMEntity: vertex state, muscle, vertex constraints |
| `api_reference/entity/hybrid_entity.md` | HybridEntity: rigid+MPM coupled simulation |
| `api_reference/entity/drone_entity.md` | DroneEntity: propeller RPM control |
| `api_reference/entity/emitter.md` | Emitter: directional/omnidirectional particle emission |
| `api_reference/entity/pbd_entity/pbd_3d.md` | PBD3DEntity: volumetric cloth/soft PBD |
| `api_reference/entity/pbd_entity/pbd_2d.md` | PBD2DEntity: 2D cloth/membrane PBD |

---

## Part 6: Materials & Morph Options

### Rigid Material

```python
gs.materials.Rigid(
    rho=None,                   # Density (kg/m³)
    friction=None,              # Friction coefficient (0.01–5.0)
    coup_friction=0.1,          # Coupling friction
    coup_softness=0.002,        # Coupling interaction softness
    coup_restitution=0.0,       # Restitution in collision coupling (0–1)
    sdf_cell_size=0.005,        # SDF grid cell size (m)
    sdf_min_res=32,             # Min SDF grid resolution
    sdf_max_res=128,            # Max SDF grid resolution
    gravity_compensation=0.0,   # 1.0 = full gravity cancellation
    needs_coup=True,            # Participate in solver coupling
)
```

---

### MPM Materials

| Material | Key Params | Use Case |
|----------|------------|----------|
| Elastic | E=3e5, nu=0.2, rho=1000, model='corotation' | Deformable elastic solids |
| ElastoPlastic | E=1e6, nu=0.2, yield_lower=2.5e-2, yield_higher=4.5e-3 | Clay, plastically deforming |
| Liquid | E=1e6, nu=0.2, rho=1000, viscous=False | Fluid simulation |
| Sand | E=1e6, nu=0.2, friction_angle=45.0 | Granular, friction-based plasticity |
| Snow | E=1e6, nu=0.2, yield_lower=2.5e-2, yield_higher=4.5e-3 | Snow with hardening |
| Muscle | E=1e6, nu=0.2, model='neohooken', n_groups=1 | Actuatable muscle tissue |

```python
gs.materials.MPM.Elastic(E=3e5, nu=0.2, rho=1000, model='corotation')
gs.materials.MPM.ElastoPlastic(E=1e6, nu=0.2, rho=1000, yield_lower=2.5e-2, yield_higher=4.5e-3)
gs.materials.MPM.Liquid(E=1e6, nu=0.2, rho=1000, viscous=False)
gs.materials.MPM.Sand(E=1e6, nu=0.2, rho=1000, friction_angle=45.0)
gs.materials.MPM.Snow(E=1e6, nu=0.2, rho=1000, yield_lower=2.5e-2, yield_higher=4.5e-3)
gs.materials.MPM.Muscle(E=1e6, nu=0.2, rho=1000, model='neohooken', n_groups=4)
# Shared base params: sampler='pbs'|'regular'|'random'
```

---

### FEM Materials

```python
gs.materials.FEM.Elastic(
    E=1e6, nu=0.2, rho=1000,
    model='linear',           # 'linear', 'stable_neohookean', 'linear_corotated'
    hydroelastic_modulus=1e7,
    friction_mu=0.1,
)
gs.materials.FEM.Muscle(E=1e6, nu=0.2, rho=1000, n_groups=1, model='linear')
gs.materials.FEM.Cloth(E=10e5, nu=0.499, rho=200, thickness=0.001, bending_stiffness=50.0)
```

---

### PBD Materials

```python
gs.materials.PBD.Cloth(
    rho=4.0,                   # kg/m²
    static_friction=0.15, kinetic_friction=0.15,
    stretch_compliance=1e-7, bending_compliance=1e-5,
    air_resistance=1e-3,
)
gs.materials.PBD.Elastic(
    rho=1000.0,
    stretch_compliance=0.0, bending_compliance=0.0, volume_compliance=0.0,
)
gs.materials.PBD.Liquid(rho=1000.0, density_relaxation=0.2, viscosity_relaxation=0.01)
```

---

### Morph Options

All morphs support: `pos=(0,0,0)`, `euler=(0,0,0)` (degrees, extrinsic x-y-z), `quat=(1,0,0,0)` (w-x-y-z, overrides euler), `visualization=True`, `collision=True`.

```python
# --- File Morphs ---
gs.morphs.URDF(
    file="path/to/robot.urdf",
    pos=(0,0,0.5),
    euler=(0,0,90.0),
    scale=1.0,
    fixed=False,                    # fix base link
    requires_jac_and_IK=True,
    merge_fixed_links=True,
    default_armature=0.1,
    links_to_keep=(),               # link names to preserve when merging
    xacro_args={},
)

gs.morphs.MJCF(
    file="path/to/model.xml",
    pos=(0,0,0),
    scale=1.0,
    default_armature=0.1,
    requires_jac_and_IK=True,
)

gs.morphs.Mesh(
    file="path/to/mesh.obj",
    pos=(0,0,0),
    scale=(1.0,1.0,1.0),            # per-axis scale for Mesh
    decimate=True,
    decimate_face_num=500,
    convexify=True,
    file_meshes_are_zup=True,       # True=Z-up, False=Y-up
)

# --- Primitive Morphs ---
gs.morphs.Box(
    size=(1.0,1.0,1.0),            # OR use lower/upper corners
    pos=(0,0,0),
    euler=(0,0,0),
    fixed=False,
)

gs.morphs.Sphere(radius=0.5, pos=(0,0,1.0), fixed=False)

gs.morphs.Cylinder(height=2.0, radius=0.25, pos=(0,0,1.0), euler=(90,0,0))

gs.morphs.Plane(
    pos=(0,0,0),
    normal=(0,0,1),
    plane_size=(1e3,1e3),           # effectively infinite
    tile_size=(1,1),
)

gs.morphs.Terrain(
    height_field=hf,                # np.ndarray (H, W) int16
    horizontal_scale=0.25,
    vertical_scale=0.005,
    # OR: n_subterrains=(2,2), subterrain_types=[...]
)
```

---

### File Reference (Part 6)

| File | Description |
|------|-------------|
| `api_reference/material/rigid.md` | Rigid: rho, friction, coup params, SDF config |
| `api_reference/material/mpm/elastic.md` | MPM.Elastic: E, nu, rho, corotation model |
| `api_reference/material/mpm/elasto_plastic.md` | MPM.ElastoPlastic: yield bounds, von Mises |
| `api_reference/material/mpm/liquid.md` | MPM.Liquid: weakly compressible fluid |
| `api_reference/material/mpm/sand.md` | MPM.Sand: Drucker-Prager, friction_angle |
| `api_reference/material/mpm/snow.md` | MPM.Snow: compression-based hardening |
| `api_reference/material/mpm/muscle.md` | MPM.Muscle: actuation, n_groups |
| `api_reference/material/fem/elastic.md` | FEM.Elastic: linear/neo-Hookean, hydroelastic |
| `api_reference/material/fem/muscle.md` | FEM.Muscle: active muscle with n_groups |
| `api_reference/material/pbd/cloth.md` | PBD.Cloth: stretch/bending compliance, air resistance |
| `api_reference/material/pbd/elastic.md` | PBD.Elastic: 3D volumetric compliance |
| `api_reference/material/pbd/liquid.md` | PBD.Liquid: density/viscosity relaxation |
| `api_reference/material/hybrid.md` | Hybrid: rigid skeleton + soft skin |
| `api_reference/options/morph/file_morph/urdf.md` | URDF: link merging, IK, xacro support |
| `api_reference/options/morph/file_morph/mjcf.md` | MJCF: articulated body loading |
| `api_reference/options/morph/file_morph/mesh.md` | Mesh: decimation, convex decomp |
| `api_reference/options/morph/primitive/box.md` | Box primitive |
| `api_reference/options/morph/primitive/sphere.md` | Sphere primitive |
| `api_reference/options/morph/primitive/cylinder.md` | Cylinder primitive |
| `api_reference/options/morph/primitive/plane.md` | Plane primitive with tiling |

---

## Part 7: Sensors, Visualization & Utilities

### Sensor APIs

```python
import genesis as gs

gs.init()
scene = gs.Scene()
robot = scene.add_entity(gs.morphs.URDF(file="robot.urdf"))
base  = robot.get_link("base_link")
ee    = robot.get_link("finger_link")

# Camera — RGB (H,W,3), depth (H,W), segmentation, normals
camera = scene.add_sensor(gs.sensors.Camera(
    res=(640, 480),
    pos=(2,0,1),
    lookat=(0,0,0.5),
))

# IMU — returns IMUData(lin_acc, ang_vel, mag) all (n_envs, 3)
imu = scene.add_sensor(gs.sensors.IMU(
    entity_idx=robot.idx,
    link_idx_local=base.idx_local,
    pos_offset=(0,0,0.1),
    acc_noise=(0.01,0.01,0.01),
    gyro_noise=(0.01,0.01,0.01),
    delay=0.01,
))

# Contact force — (n_envs, 3) in Newtons
contact = scene.add_sensor(gs.sensors.ContactForce(
    entity_idx=robot.idx,
    link_idx_local=ee.idx_local,
))

# Lidar — returns RaycasterData(points (n_envs,*shape,3), distances (n_envs,*shape))
lidar = scene.add_sensor(gs.sensors.Lidar(
    pattern=gs.sensors.SphericalPattern(fov_horizontal=360.0, fov_vertical=30.0),
    entity_idx=robot.idx,
    pos_offset=(0,0,0.2),
    max_range=100.0,
))

scene.build(n_envs=8)

for step in range(1000):
    scene.step()
    rgb, _, _, _  = camera.render(rgb=True)    # (480, 640, 3)
    imu_data      = imu.read()                  # IMUData NamedTuple
    force         = contact.read()              # (8, 3)
    lidar_data    = lidar.read()                # RaycasterData NamedTuple
    all_data      = scene.read_sensors()        # bulk batched per class
```

---

### Differentiation (gs.Tensor)

Genesis Tensors are PyTorch tensors with scene metadata, enabling autodiff through physics.

```python
import genesis as gs
import torch

gs.init()
scene = gs.Scene(sim_options=gs.options.SimOptions(requires_grad=True))
robot = scene.add_entity(gs.morphs.URDF(file="robot.urdf"))
scene.build()

# Learnable parameters
control_force = torch.zeros(3, device=gs.device, requires_grad=True, dtype=gs.tc_float)
optimizer = torch.optim.Adam([control_force], lr=0.01)

for iteration in range(100):
    optimizer.zero_grad()
    robot.set_pos([0,0,0])
    robot.set_vel([0,0,0])
    for step in range(100):
        robot.apply_impulse(control_force)
        scene.step()
    loss = ((robot.get_pos() - target_pos)**2).sum()
    loss.backward()   # gradients flow through physics
    optimizer.step()

# State returned by get_pos(), get_vel(), get_qpos() are genesis.grad.Tensor
# Detach: tensor.detach(sceneless=True) or tensor.sceneless()
```

**Key types:**
- `gs.tc_float` → `torch.float32`
- `gs.tc_int` → `torch.int32`
- `gs.device` → active backend device

---

### Utilities

**Geometry utilities** (`genesis.utils.geom`) — all use **(w,x,y,z)** quaternion convention:
```python
gs.utils.geom.axis_angle_to_quat(angle, axis)
gs.utils.geom.euler_to_quat(euler)        # degrees, extrinsic x-y-z
gs.utils.geom.quat_to_xyz(quat, rpy=True, degrees=True)
gs.utils.geom.quat_to_R(quat)
gs.utils.geom.R_to_quat(R)
gs.utils.geom.inv_quat(quat)
gs.utils.geom.transform_quat_by_quat(q2, q1)   # compose rotations
gs.utils.geom.transform_by_quat(point, quat)
gs.utils.geom.transform_by_trans_quat(point, pos, quat)
gs.utils.geom.inv_transform_by_trans_quat(transformed, pos, quat)
gs.utils.geom.slerp(q0, q1, t)
gs.utils.geom.normalize(vector)
```

**Constants / Enums:**
```python
# Backends
gs.gpu, gs.cpu, gs.cuda, gs.metal, gs.amdgpu

# Joint types
gs.JOINT_TYPE.FIXED, REVOLUTE, PRISMATIC, SPHERICAL, FREE

# Control modes
gs.CTRL_MODE.FORCE, VELOCITY, POSITION

# Integrators
gs.integrator.Euler, implicitfast, approximate_implicitfast

# Constraint solvers
gs.constraint_solver.CG, Newton

# Broadphase methods
gs.broadphase_traversal.SAP, ALL_VS_ALL
```

---

### Visualization & Recording

```python
import genesis as gs
import cv2

gs.init()
scene = gs.Scene(
    viewer_options=gs.options.ViewerOptions(
        camera_pos=(3, 0, 2),
        camera_lookat=(0, 0, 0.5),
        res=(1280, 720),
        camera_fov=45,
        max_FPS=60,
        run_in_thread=True,
    ),
    show_viewer=True,
)
robot  = scene.add_entity(gs.morphs.URDF(file="robot.urdf"))
camera = scene.add_camera(res=(640,480), pos=(3,0,2), lookat=(0,0,0.5))
scene.build()

# Interactive viewer controls:
# Left-drag → orbit; Right-drag → pan; Scroll → zoom; Space → pause/resume

# Save video
fourcc  = cv2.VideoWriter_fourcc(*'mp4v')
writer  = cv2.VideoWriter('simulation.mp4', fourcc, 30.0, (640,480))

for i in range(300):
    scene.step()
    scene.visualizer.update()
    rgb, _, _, _ = camera.render(rgb=True)
    writer.write(rgb[..., ::-1].astype('uint8'))  # RGB→BGR

writer.release()
```

---

### File Reference (Part 7)

| File | Description |
|------|-------------|
| `api_reference/sensor/camera.md` | Camera: RGB, depth, segmentation, normal rendering |
| `api_reference/sensor/contact.md` | ContactForce and ContactSensor: force (N) and boolean |
| `api_reference/sensor/imu.md` | IMU: lin_acc/ang_vel/mag with noise/drift/delay |
| `api_reference/sensor/raycaster.md` | Lidar and DepthCamera ray-based sensing |
| `api_reference/differentiation/tensor.md` | gs.Tensor: autodiff through physics |
| `api_reference/differentiation/creation_ops.md` | Tensor creation ops for differentiable simulation |
| `api_reference/utilities/constants.md` | Enums: backends, joint types, control modes, integrators |
| `api_reference/utilities/geometry.md` | Quaternion/transform utils, (w,x,y,z) convention |
| `api_reference/utilities/tensor_utils.md` | tensor↔array conversion, tc_float/tc_int types |
| `api_reference/visualization/cameras/camera.md` | Camera class for multi-type rendering |
| `api_reference/visualization/viewer.md` | Interactive real-time viewer |
| `api_reference/recording/recorder.md` | Base Recorder for custom backends |
| `api_reference/recording/recorder_manager.md` | Coordinate multiple recorders |
| `api_reference/options/vis/viewer.md` | ViewerOptions: res, camera pos, FOV, FPS |
