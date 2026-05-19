# Genesis Examples Index

Genesis 라이브러리의 예제 파일 목록과 각 예제가 시연하는 기능을 정리한 인덱스입니다.

---

## 튜토리얼 (tutorials/)

Genesis를 처음 배우는 사용자를 위한 단계별 예제.

| 파일 | 설명 |
|------|------|
| [hello_genesis.py](tutorials/hello_genesis.py) | Genesis의 가장 기본적인 시뮬레이션 설정 및 실행 |
| [control_your_robot.py](tutorials/control_your_robot.py) | PD 제어, 속도 제어, 힘 제어를 포함한 다양한 로봇 제어 방식 시연 |
| [parallel_simulation.py](tutorials/parallel_simulation.py) | GPU를 사용한 20개 병렬 환경의 고속 로봇 시뮬레이션 |
| [selecting_rendered_envs.py](tutorials/selecting_rendered_envs.py) | 여러 병렬 환경 중 선택적으로 특정 환경만 렌더링하기 |
| [position_control_comparison.py](tutorials/position_control_comparison.py) | 위치 제어와 위치-속도 제어의 추적 정확도 비교 |
| [IK_motion_planning_grasp.py](tutorials/IK_motion_planning_grasp.py) | 경로 계획 및 역운동학을 이용한 로봇 집기(grasping) 동작 시연 |
| [batched_IK.py](tutorials/batched_IK.py) | 16개의 병렬 환경에서 Franka 로봇의 일괄 역운동학 계산 |
| [mpm.py](tutorials/mpm.py) | MPM 소재를 사용한 탄성·액체·소성 변형 재료의 동시 시뮬레이션 |
| [sph_liquid.py](tutorials/sph_liquid.py) | SPH(Smoothed Particle Hydrodynamics) 기반 액체 시뮬레이션 |
| [pbd_cloth.py](tutorials/pbd_cloth.py) | PBD(위치 기반 동역학) 천 시뮬레이션 |
| [advanced_muscle.py](tutorials/advanced_muscle.py) | MPM과 FEM 연성체에 근육 액추에이터를 설정하여 생물학적 움직임 시뮬레이션 |
| [advanced_worm.py](tutorials/advanced_worm.py) | 4개의 근육 그룹으로 분할된 웜 로봇의 움직임 제어 |
| [advanced_hybrid_robot.py](tutorials/advanced_hybrid_robot.py) | 강체와 연성체를 결합한 하이브리드 로봇에 근육 액추에이터 적용 |
| [advanced_IK_multilink.py](tutorials/advanced_IK_multilink.py) | Franka 로봇의 다중 링크에 대한 멀티링크 역운동학 계산 |
| [visualization.py](tutorials/visualization.py) | RGB, 깊이, 세분화, 법선 맵을 포함한 다양한 렌더링 모드 및 비디오 저장 |
| [draw_debug.py](tutorials/draw_debug.py) | 디버그 박스, 라인, 화살표, 구, 프레임 등 시각화 객체 생성 및 제거 |
| [entity_name.py](tutorials/entity_name.py) | Genesis의 자동 생성 이름과 사용자 정의 이름 시스템 및 엔티티 조회 API |
| [interactive_debugging.py](tutorials/interactive_debugging.py) | IPython 대화형 모드를 통한 시뮬레이션 디버깅 |

---

## 강체 시뮬레이션 (rigid/)

강체 역학, 로봇 제어, 역기구학, 지형 등을 다루는 예제.

### 기본 강체 및 로봇 제어

| 파일 | 설명 |
|------|------|
| [single_franka.py](rigid/single_franka.py) | 기본 Franka 로봇 시뮬레이션 설정 |
| [single_franka_envs.py](rigid/single_franka_envs.py) | 다중 환경 렌더링 및 카메라 출력(색상, 깊이, 세분화) 캡처 |
| [single_franka_batch_render.py](rigid/single_franka_batch_render.py) | 여러 카메라, 배치 텍스처, 세분화 및 법선 맵을 포함한 렌더링 기능 시연 |
| [franka_cube.py](rigid/franka_cube.py) | Franka 로봇과 큐브 오브젝트를 포함한 기본 시뮬레이션 장면 설정 |
| [control_franka.py](rigid/control_franka.py) | Franka 로봇의 위치·속도·힘 제어를 순차적으로 보여주는 PD 제어 예제 |
| [control_mesh.py](rigid/control_mesh.py) | 메시 오브젝트의 기저 관절을 PD 제어로 조작하는 방법 |
| [apply_external_force_torque.py](rigid/apply_external_force_torque.py) | 외부 힘과 토크를 동적으로 적용하여 물체의 운동을 제어 |
| [gravity_compensation.py](rigid/gravity_compensation.py) | 다양한 중력 보상 수준을 가진 여러 Franka 로봇 비교 |
| [suction_cup.py](rigid/suction_cup.py) | Franka 로봇이 welding 제약으로 객체를 파지하고 이동시키는 흡착 컵 시뮬레이션 |
| [closed_loop.py](rigid/closed_loop.py) | 사중 연결기(four-bar linkage)의 폐루프 제약 조건 시뮬레이션 |

### 역기구학 (IK) 및 경로 계획

| 파일 | 설명 |
|------|------|
| [ik_franka.py](rigid/ik_franka.py) | 원형 궤적을 따르기 위해 Franka 로봇의 역기구학 계산 및 오차 반환 |
| [ik_franka_batched.py](rigid/ik_franka_batched.py) | 64개의 병렬 환경에서 Franka 로봇의 배치 역기구학 계산 |
| [ik_shadow_hand.py](rigid/ik_shadow_hand.py) | Shadow Hand의 특정 손가락을 목표 위치로 이동시키기 위한 역기구학 |
| [ik_duck.py](rigid/ik_duck.py) | 메시 오브젝트(오리)의 끝점에 대해 역기구학 문제 해결 |
| [ik_custom_chain.py](rigid/ik_custom_chain.py) | 사용자 정의 운동학 체인에 대한 역기구학 계산 |
| [diffik_controller.py](rigid/diffik_controller.py) | 미분 역기구학(differential IK)을 이용한 자코비안 기반 제어기 구현 |
| [grasp_bottle.py](rigid/grasp_bottle.py) | Franka 로봇이 병을 파지하기 위해 역기구학과 경로 계획 사용 |

### 메시 및 물리 속성

| 파일 | 설명 |
|------|------|
| [convex_decomposition.py](rigid/convex_decomposition.py) | 비볼록 메시 자산을 로드하고 물리 시뮬레이션 수행 |
| [nonconvex_mesh.py](rigid/nonconvex_mesh.py) | 비볼록 메시를 물리 시뮬레이션에 포함시키는 기본 예제 |
| [merge_entities.py](rigid/merge_entities.py) | URDF와 MJCF 포맷의 팔과 손을 분리 로드 후 부착(merge)하는 방법 |
| [set_phys_attr.py](rigid/set_phys_attr.py) | 다중 환경에서 Franka 로봇의 물리 속성(강성, 감쇠, 질량 등)을 다르게 설정 |
| [domain_randomization.py](rigid/domain_randomization.py) | 다중 환경에서 물리 매개변수를 무작위로 변경하여 도메인 랜덤화 시연 |
| [heterogeneous_simulation.py](rigid/heterogeneous_simulation.py) | 환경별로 다른 기하학 변수를 할당하여 불균질 시뮬레이션 수행 |

### 센서 및 측정

| 파일 | 설명 |
|------|------|
| [accelerometer_duck.py](rigid/accelerometer_duck.py) | 메시 오브젝트의 링크 가속도를 시뮬레이션 중에 측정하고 시각화 |
| [accelerometer_franka.py](rigid/accelerometer_franka.py) | Franka 로봇의 링크 가속도를 계산하고 유한차분과 비교하여 검증 |

### 지형

| 파일 | 설명 |
|------|------|
| [terrain_height_field.py](rigid/terrain_height_field.py) | 높이 필드를 정의하여 불규칙한 지형을 생성하고 시각화 |
| [terrain_subterrain.py](rigid/terrain_subterrain.py) | 2×2 부분 지형으로 구성된 이질적 지형에서 100개의 공 시뮬레이션 |
| [terrain_from_mesh.py](rigid/terrain_from_mesh.py) | 메시를 높이 필드로 변환하여 복잡한 지형 시뮬레이션 |

### 멀티 GPU

| 파일 | 설명 |
|------|------|
| [multi_gpu.py](rigid/multi_gpu.py) | 다중 GPU에서 병렬 시뮬레이션을 실행하는 방법 |

---

## 충돌 시뮬레이션 (collision/)

강체 충돌 필터링 및 충격 시뮬레이션.

| 파일 | 설명 |
|------|------|
| [contype.py](collision/contype.py) | 비트마스크 기반의 contype과 conaffinity를 사용하여 선택적 충돌 감지 필터링 |
| [pyramid.py](collision/pyramid.py) | 쌓인 박스들이 중력으로 인해 무너지는 피라미드 구조의 강체 동역학 시뮬레이션 |
| [tower.py](collision/tower.py) | 번갈아 쌓인 박스 탑 위에 대형 물체가 낙하하여 구조물을 붕괴시키는 충돌 시뮬레이션 |

---

## 다중 물리 결합 (coupling/)

서로 다른 물리 솔버(Rigid, MPM, SPH, FEM, PBD)를 결합한 예제.

| 파일 | 설명 |
|------|------|
| [cloth_on_rigid.py](coupling/cloth_on_rigid.py) | PBD 천이 고정된 구체 위에서 낙하하는 중력 시뮬레이션 |
| [cloth_attached_to_rigid.py](coupling/cloth_attached_to_rigid.py) | PBD 천 시뮬레이션에서 강체에 천의 파티클을 고정하고 해제하는 기능 |
| [cut_dragon.py](coupling/cut_dragon.py) | MPM 탄성체로 만든 드래곤 메시가 회전하는 절단 도구로 절단되는 변형 시뮬레이션 |
| [grasp_soft_cube.py](coupling/grasp_soft_cube.py) | MPM 탄성체 정육면체를 Franka 로봇이 집어서 들어올리는 파지 작업 시뮬레이션 |
| [rigid_mpm_attachment.py](coupling/rigid_mpm_attachment.py) | MPM 파티클의 일부를 강체 박스에 소프트 구속으로 연결한 후 박스를 위아래로 움직이는 시뮬레이션 |
| [fem_cube_linked_with_arm.py](coupling/fem_cube_linked_with_arm.py) | FEM 탄성 정육면체의 특정 정점을 로봇 팔의 끝효과기에 구속하여 제어 |
| [flush_cubes.py](coupling/flush_cubes.py) | MPM 탄성체 물체(정육면체, 구, 원기둥)에 두 개의 유체 에미터가 분사되는 장면 시뮬레이션 |
| [sand_wheel.py](coupling/sand_wheel.py) | 모래(MPM) 에미터가 여러 개의 고정된 바퀴에 분사되는 장면 시뮬레이션 |
| [water_wheel.py](coupling/water_wheel.py) | SPH 또는 MPM 액체가 고정된 바퀴 위에 분사되는 장면 시뮬레이션 |
| [sph_rigid.py](coupling/sph_rigid.py) | SPH 액체에 강체 정육면체가 떨어져서 충돌하는 장면 시뮬레이션 |
| [sph_mpm.py](coupling/sph_mpm.py) | SPH 액체와 MPM 탄성체(오리 모양)가 함께 상호작용하는 다중 물리 시뮬레이션 |

---

## IPC 결합기 (IPC_Solver/)

Incremental Potential Contact(IPC) 솔버를 사용한 정밀 접촉 시뮬레이션.

| 파일 | 설명 |
|------|------|
| [ipc_objects_falling.py](IPC_Solver/ipc_objects_falling.py) | IPC 솔버로 천 메시와 여러 강체 정육면체가 낙하하는 장면에서 정밀한 접촉 시뮬레이션 |
| [ipc_momentum.py](IPC_Solver/ipc_momentum.py) | IPC 솔버를 사용하여 FEM 탄성체와 강체 사이의 충돌에서 운동량 보존 검증 |
| [ipc_robot_grasp_cube.py](IPC_Solver/ipc_robot_grasp_cube.py) | IPC 솔버를 사용하여 Franka 로봇이 FEM 탄성 정육면체(또는 강체)를 집고 들어올리는 파지 시뮬레이션 |
| [ipc_robot_cloth_teleop.py](IPC_Solver/ipc_robot_cloth_teleop.py) | IPC 솔버를 사용하여 Franka 로봇이 키보드 조종으로 두 개의 천 메시를 조작하는 인터랙티브 시뮬레이션 |

---

## SAP 결합기 (sap_coupling/)

Smooth and Accurate Penetration(SAP) 결합기를 사용한 FEM-강체 결합 예제.

| 파일 | 설명 |
|------|------|
| [fem_sphere_and_cube.py](sap_coupling/fem_sphere_and_cube.py) | SAP 결합기로 두 개의 FEM 탄성체(구와 정육면체)가 중력 아래에서 충돌하고 변형되는 시뮬레이션 |
| [fem_fixed_constraint.py](sap_coupling/fem_fixed_constraint.py) | SAP 결합기를 사용하여 FEM 메시의 한 정점을 고정 구속으로 원형 경로를 그리도록 제어 |
| [franka_grasp_fem_sphere.py](sap_coupling/franka_grasp_fem_sphere.py) | SAP 결합기를 사용하여 Franka 로봇이 FEM 탄성 구체를 집고 들어올리는 파지 시뮬레이션 |
| [franka_grasp_rigid_cube.py](sap_coupling/franka_grasp_rigid_cube.py) | SAP 결합기를 사용하여 Franka 로봇이 강체 정육면체를 집고 들어올리는 파지 시뮬레이션 |

---

## 센서 (sensors/)

카메라, IMU, LiDAR, 촉각, 접촉력 등 다양한 센서 예제.

| 파일 | 설명 |
|------|------|
| [camera_as_sensor.py](sensors/camera_as_sensor.py) | 다양한 렌더링 백엔드(Rasterizer, Raytracer, BatchRenderer)를 사용한 카메라 센서 구현 및 부착 |
| [imu_franka.py](sensors/imu_franka.py) | Franka 로봇의 말단부에 IMU 센서를 부착하여 노이즈와 지연을 포함한 센서 데이터 측정 |
| [contact_force_go2.py](sensors/contact_force_go2.py) | Go2 로봇의 발(foot) 링크에 접촉력 센서를 부착하여 실시간 센서 데이터 수집 및 시각화 |
| [lidar_teleop.py](sensors/lidar_teleop.py) | 키보드 조종을 통해 로봇의 LiDAR/깊이 카메라 센서 데이터를 실시간으로 시각화 |
| [depth_camera_custom_vverts.py](sensors/depth_camera_custom_vverts.py) | 강체 및 운동학적 엔티티에 부착된 깊이 카메라로 변형되는 메시 객체 캡처 |
| [tactile_franka.py](sensors/tactile_franka.py) | Franka 그리퍼의 여러 촉각 센서 유형(Elastomer, ContactDepth, Kinematic, Proximity)의 상호작용 시연 |
| [tactile_sandbox.py](sensors/tactile_sandbox.py) | 고정된 촉각 센서 패드와 다양한 객체 간의 상호작용을 통한 촉감 센서 데이터 비교 |
| [surface_distance_shadowhand.py](sensors/surface_distance_shadowhand.py) | Shadow Hand의 손가락 끝에 표면 거리 프로브를 부착하여 객체와의 거리 측정 |
| [temperature_grid.py](sensors/temperature_grid.py) | 플랫폼 표면의 온도 그리드 센서를 통해 접촉 기반 온도 혼합 시뮬레이션 |

---

## 렌더링 (rendering/)

다양한 카메라 및 렌더링 기능 예제.

| 파일 | 설명 |
|------|------|
| [demo.py](rendering/demo.py) | RayTracer를 사용한 다양한 재질과 텍스처의 고품질 렌더링 데모 |
| [follow_entity.py](rendering/follow_entity.py) | 카메라가 움직이는 객체를 추적하는 동적 뷰포인트 제어 기능 |
| [moving_camera.py](rendering/moving_camera.py) | 카메라 위치를 프레임마다 변경하여 동적 시점에서의 이미지 렌더링 |
| [speed_test.py](rendering/speed_test.py) | GPU 기반 렌더링 성능 벤치마킹 및 FPS 측정 |

---

## 보행 로봇 (locomotion/)

사족보행 로봇 Go2의 강화학습 기반 보행 정책 학습 및 평가.

| 파일 | 설명 |
|------|------|
| [go2_env.py](locomotion/go2_env.py) | 보행 속도 및 회전 속도 명령을 추적하는 사족보행 로봇 강화학습 환경 |
| [go2_train.py](locomotion/go2_train.py) | PPO 알고리즘으로 사족보행 로봇의 전진 보행 정책 학습 |
| [go2_eval.py](locomotion/go2_eval.py) | 학습된 보행 정책을 로드하여 실행하고 시각화하는 평가 스크립트 |
| [go2_backflip.py](locomotion/go2_backflip.py) | 미리 학습된 정책으로 사족보행 로봇이 공중제비를 수행하는 운동 제어 |

---

## 물체 조작 (manipulation/)

Franka 로봇의 물체 파지 작업 강화학습 및 모방 학습.

| 파일 | 설명 |
|------|------|
| [grasp_env.py](manipulation/grasp_env.py) | 스테레오 카메라 센서와 강화학습을 위한 파지 작업 환경 |
| [grasp_train.py](manipulation/grasp_train.py) | 강화학습 단계와 행동 모방 단계를 거쳐 로봇 파지 정책을 이단계로 학습 |
| [grasp_eval.py](manipulation/grasp_eval.py) | 강화학습 또는 행동 모방으로 학습된 파지 정책을 평가 |
| [behavior_cloning.py](manipulation/behavior_cloning.py) | 스테레오 RGB 이미지와 로봇 상태 관찰로부터 행동과 물체 자세를 학습하는 행동 모방 |

---

## 드론 (drone/)

드론 제어, 경로 추종, 강화학습 호버링.

| 파일 | 설명 |
|------|------|
| [fly.py](drone/fly.py) | 미리 기록된 모터 회전수 궤적을 따라 드론이 비행하는 기본 시뮬레이션 |
| [fly_route.py](drone/fly_route.py) | PID 컨트롤러를 이용하여 순차적인 목표 지점들로 드론을 유도하는 비행 예제 |
| [quadcopter_controller.py](drone/quadcopter_controller.py) | 계층적 PID 컨트롤러를 통해 위치·속도·자세 제어를 수행하는 드론 컨트롤러 |
| [interactive_drone.py](drone/interactive_drone.py) | 키보드 입력으로 실시간 상호작용하며 드론의 추력과 회전을 제어하는 예제 |
| [hover_env.py](drone/hover_env.py) | 강화학습 기반의 드론 호버링 환경 (목표 위치 도달 보상 함수 포함) |
| [hover_train.py](drone/hover_train.py) | PPO 알고리즘으로 대규모 병렬 환경에서 드론 호버링 정책 학습 |
| [hover_eval.py](drone/hover_eval.py) | 학습된 드론 호버링 정책을 로드하여 시각화하며 평가하는 스크립트 |

---

## 운동학 (kinematic/)

물리 시뮬레이션 없이 순수 기구학 동작을 다루는 예제.

| 파일 | 설명 |
|------|------|
| [go2_kinematic.py](kinematic/go2_kinematic.py) | 물리 시뮬레이션 로봇과 함께 정현파 궤적을 따르는 시각화 전용의 기구학적 유령 로봇 비교 |

---

## 고급 주제 (루트 레벨)

| 파일 | 설명 |
|------|------|
| [differentiable_push.py](differentiable_push.py) | 미분 가능한 시뮬레이션을 통해 역전파로 물체 밀기 작업의 제어 신호 최적화 |
| [ddp_multi_gpu.py](ddp_multi_gpu.py) | PyTorch DDP를 활용한 다중 GPU 분산 학습으로 강화학습 정책 병렬 훈련 |
| [elastic_dragon.py](elastic_dragon.py) | PBD 탄성 재료를 사용하여 드래곤 메시의 탄성 변형 시뮬레이션 |
| [pbd_liquid.py](pbd_liquid.py) | PBD 방식의 액체 시뮬레이션으로 밀도와 점성을 조절한 유체의 물리적 거동 모델링 |
| [smoke.py](smoke.py) | 격자 기반 유체 시뮬레이션으로 공전하는 제트에 의해 생성되는 연기의 동적 거동 시각화 |
| [fem_hard_and_soft_constraint.py](fem_hard_and_soft_constraint.py) | FEM 시뮬레이션에서 하드 제약과 소프트 제약을 적용하여 기하학적 변형 제어 |
| [hibernation.py](hibernation.py) | 정지한 강체를 수면 상태로 전환하여 계산량을 줄이는 하이버네이션 기능의 성능 개선 효과 비교 |
| [keyboard_teleop.py](keyboard_teleop.py) | 키보드 입력을 통해 로봇 팔을 원격 조종하고 역기구학으로 제어하는 인터랙티브 시뮬레이션 |
| [render_async.py](render_async.py) | 별도의 스레드에서 시뮬레이션을 실행하면서 메인 스레드에서 뷰어를 비동기로 렌더링 |

---

## GUI 플러그인 (gui/)

| 파일 | 설명 |
|------|------|
| [imgui_joint_control.py](gui/imgui_joint_control.py) | ImGui 오버레이를 통해 관절 슬라이더로 실시간 상호작용적 제어 및 시뮬레이션 조작 |

---

## 뷰어 플러그인 (viewer_plugin/)

| 파일 | 설명 |
|------|------|
| [mesh_point_selector.py](viewer_plugin/mesh_point_selector.py) | 마우스 클릭으로 메시 표면의 점을 선택하고 로컬 좌표로 저장하는 뷰어 플러그인 |
| [mouse_interaction.py](viewer_plugin/mouse_interaction.py) | 마우스로 객체를 상호작용하는 뷰어 플러그인 (위치 설정 또는 스프링 힘 적용) |

---

## USD 임포트 (usd/)

| 파일 | 설명 |
|------|------|
| [import_stage.py](usd/import_stage.py) | USD 파일로부터 복잡한 다중 링크 어셈블리(냉장고) 로드 및 관절 애니메이션 |

---

## 속도 벤치마크 (speed_benchmark/)

Genesis의 대규모 병렬 시뮬레이션 성능을 측정하는 벤치마크.

| 파일 | 설명 |
|------|------|
| [franka.py](speed_benchmark/franka.py) | 30,000개 병렬 환경에서 Franka 로봇의 초고속 시뮬레이션 벤치마크 (43M FPS) |
| [anymal_c.py](speed_benchmark/anymal_c.py) | 30,000개 병렬 환경에서 ANYmal C 사족보행 로봇의 초고속 시뮬레이션 벤치마크 (14.4M FPS) |
