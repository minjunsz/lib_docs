# tyro 치트시트

진입점: `tyro.cli(type_or_fn, default=..., config=(...,))`  
snake_case 필드 → `--kebab-case` 플래그, 중첩 → `--parent.child`

---

## 기본 패턴

```python
import tyro
from dataclasses import dataclass, field
from typing import Literal
import enum

class Optimizer(enum.Enum):
    ADAM = "adam"
    SGD = "sgd"

@dataclass
class ModelConfig:
    """모델 설정."""
    hidden_dim: int = 256
    """Hidden dimension size."""
    num_layers: int = 4

@dataclass
class TrainConfig:
    """학습 설정."""
    model: ModelConfig                          # 중첩 → --model.hidden-dim, --model.num-layers
    lr: float = 1e-3
    optimizer: Optimizer = Optimizer.ADAM       # --optimizer {ADAM,SGD}
    precision: Literal["fp16", "bf16", "fp32"] = "bf16"  # --precision {fp16,bf16,fp32}
    amp: bool = False                           # --amp / --no-amp
    verbose: bool = True                        # --verbose / --no-verbose

cfg = tyro.cli(TrainConfig)
# $ python train.py --model.hidden-dim 512 --optimizer SGD --amp
```

---

## PyTorch 분산 학습

```python
# rank != 0인 프로세스에서 출력 억제
cfg = tyro.cli(TrainConfig, console_outputs=(rank == 0))          # DDP
cfg = tyro.cli(TrainConfig, console_outputs=accelerator.is_main_process)  # HuggingFace
```

---

## 기본값 오버라이드

```python
# 코드에서 기본값 변경 (e.g. config 파일 로드 후)
cfg = tyro.cli(TrainConfig, default=TrainConfig(
    model=ModelConfig(hidden_dim=1024),
    lr=3e-4,
))
```

---

## reference에서 누락된 항목 (tyro_reference.md 줄 번호)

- **함수 기반 CLI** (`def main(...)` → `tyro.cli(main)`) — L10
- **일반 클래스 `__init__` 기반** — L42
- **멀티값 인수** (`list[T]`, `dict[K,V]`, `tuple[T,...]`) — L54
- **`bool | None`**, `FlagConversionOff` — L64
- **유니온 타입** (구조체 유니온 → 서브커맨드 자동 변환) — L100
- **포지셔널 인수** (`/` 문법, `tyro.conf.Positional[T]`) — L112
- **`tyro.conf` 어노테이션** (`Fixed`, `UsePythonSyntaxForLiteralCollections`, `arg()`) — L124
- **인수 별칭** (`aliases=["-b"]`) — L142
- **카운터 인수** (`UseCounterAction[int]`) — L150
- **컨테이너 안의 중첩 구조** (`tuple[RGB, RGB]`, `dict[str, RGB]`) — L192
- **TypedDict** (`total=False`, `NotRequired`) — L204
- **NamedTuple** — L218
- **Pydantic** (`BaseModel`) — L231
- **attrs** (`@attr.s`) — L241
- **msgspec** (`msgspec.Struct`) — L253
- **ml_collections** (`ConfigDict`, `FieldReference`) — L261
- **서브커맨드** (`Union` → 서브커맨드, `SubcommandApp`, `subcommand_cli_from_dict`, 중첩 서브커맨드) — L282
- **`tyro.MISSING`** (CLI에서 필수로 강제) — L380
- **YAML 설정 오버라이드** — L386
- **베이스 설정 선택** (`overridable_config_cli`) — L395
- **제네릭** (`Generic[T]`, Python 3.12+ 문법) — L409
- **커스텀 생성자** (`arg(constructor=...)`, `PrimitiveConstructorSpec`, `ConstructorRegistry`) — L450
- **JAX/Flax 통합** (`nn.Module` 파싱) — L528
- **PyTorch Lightning** (`console_outputs=trainer.is_global_zero`) — L525
```
