# tyro 라이브러리 사용법 참조

`tyro`는 Python 타입 어노테이션으로부터 CLI를 자동 생성하는 라이브러리입니다.
핵심 진입점: `tyro.cli(type_or_callable, ...)`.

---

## 1. Basics (기초)

### 함수에서 CLI 생성
```python
import tyro

def main(field1: str, field2: int = 3) -> None:
    """Args:
        field1: A string field.
        field2: A numeric field, with a default value.
    """
    print(field1, field2)

if __name__ == "__main__":
    tyro.cli(main)
# $ python main.py --field1 hello --field2 10
```

### 데이터클래스에서 CLI 생성
```python
from dataclasses import dataclass
import tyro

@dataclass
class Args:
    """설명은 helptext에 표시됩니다."""
    field1: str        # 필드 docstring도 helptext에 표시
    """A string field."""
    field2: int = 3
    """A numeric field."""

args = tyro.cli(Args)
```

### 일반 클래스 (`__init__` 기반)
```python
class Args:
    def __init__(self, field1: str, field2: int, flag: bool = False):
        """Args:
            field1: ...
        """
        self.data = [field1, field2, flag]

args = tyro.cli(Args)
```

### 멀티값 인수
```python
@dataclass
class Config:
    source_paths: tuple[pathlib.Path, ...]   # 가변 길이
    dimensions: tuple[int, int] = (32, 32)   # 고정 길이
# $ python cfg.py --source-paths ./a ./b --dimensions 16 16
```
- `list[T]`, `set[T]`, `dict[K, V]`, `tuple[T, ...]` 모두 지원

### 불리언 & 플래그
```python
@dataclass
class Args:
    boolean: bool              # --boolean True / --boolean False (명시적)
    optional_boolean: bool | None = None  # --optional-boolean None/True/False
    flag_a: bool = False       # --flag-a (True로), --no-flag-a (False로)
    flag_b: bool = True        # --no-flag-b (False로)
```
- `tyro.conf.FlagConversionOff` 로 플래그 자동 변환 끄기 가능

### Literal (선택지 제한)
```python
from typing import Literal

@dataclass
class Args:
    string: Literal["red", "green"] = "red"
    number: Literal[0, 1, 2] = 0
# --string {red,green}, --number {0,1,2}
```

### Enum
```python
import enum

class Color(enum.Enum):
    RED = enum.auto()
    BLUE = enum.auto()

@dataclass
class Config:
    color: Color = Color.RED
# --color {RED,BLUE}
```

### 유니온 타입
```python
from typing import Optional

@dataclass
class Args:
    union_over_types: int | str = 0        # INT|STR 자동 처리
    string_or_enum: Literal["red"] | Color = "red"
    integer: Optional[Literal[0, 1, 2]] = None  # Optional[T] == T | None
```
- 유니온이 구조체 타입(dataclass 등)이면 → 서브커맨드로 변환

### 포지셔널 인수
```python
def main(
    source: pathlib.Path,
    dest: pathlib.Path,
    /,          # 이 앞은 포지셔널
    verbose: bool = False,
) -> None: ...
# $ python main.py ./a ./b --verbose
```
- `tyro.conf.Positional[T]`로 dataclass 필드를 포지셔널로 만들 수도 있음

### `tyro.conf` 어노테이션 (Annotated와 함께)
```python
from typing_extensions import Annotated

@dataclass
class Args:
    positional: tyro.conf.Positional[int]
    fixed: tyro.conf.Fixed[int] = 5          # CLI에서 변경 불가
    tuple_arg: tyro.conf.UsePythonSyntaxForLiteralCollections[tuple[int, float]] = (1, 2.0)
    manual: Annotated[str, tyro.conf.arg(
        name="renamed",
        metavar="STRING",
        help="Overridden helptext!",
    )] = "Hello"

tyro.cli(Args, config=(tyro.conf.FlagConversionOff,))  # 전역 옵션
```

### 인수 별칭 (aliases)
```python
def checkout(
    branch: Annotated[str, tyro.conf.arg(aliases=["-b"])],
) -> None: ...
# $ python checkout.py -b main  또는  --branch main
```

### 카운터 인수
```python
from tyro.conf import UseCounterAction

def main(
    verbosity: UseCounterAction[int],
    aliased: Annotated[UseCounterAction[int], tyro.conf.arg(aliases=["-v"])],
) -> None: ...
# $ python main.py --verbosity --verbosity   → verbosity=2
# $ python main.py -vvv                      → aliased=3
```

---

## 2. Hierarchical Structures (계층 구조)

### 중첩 데이터클래스
```python
@dataclass
class OptimizerConfig:
    learning_rate: float = 3e-4
    weight_decay: float = 1e-2

@dataclass
class Config:
    opt: OptimizerConfig    # 중첩 구조 → --opt.learning-rate, --opt.weight-decay
    seed: int = 0

tyro.cli(Config)
```

### 함수 인수로 구조체 사용
```python
def train(out_dir: pathlib.Path, config: Config) -> None:
    """Args:
        out_dir: Where to save.
        config: Experiment configuration.
    """
tyro.cli(train)
# --out-dir, --config.seed, --config.optimizer.learning-rate 등
```

### 컨테이너 안의 중첩 구조
```python
@dataclass
class Args:
    color_tuple: tuple[RGB, RGB]           # tuple 길이 추론 필요
    color_dict: dict[str, RGB] = field(
        default_factory=lambda: {"red": RGB(255,0,0)}
    )
# --color-tuple.0.r, --color-dict.red.r 등
# ⚠️ list/tuple 안의 구조체: 길이가 어노테이션이나 기본값에서 추론 가능해야 함
```

### TypedDict
```python
from typing import TypedDict
from typing_extensions import NotRequired

class DictSchema(TypedDict, total=False):  # total=False → 모든 키 선택적
    learning_rate: float
    betas: tuple[float, float]

class DictSchemaB(TypedDict):
    learning_rate: NotRequired[float]      # 특정 키만 선택적
    betas: tuple[float, float]
```

### NamedTuple
```python
from typing import NamedTuple

class Color(NamedTuple):
    r: int; g: int; b: int

class Args(NamedTuple):
    color: tuple[int, int, int] = (255, 0, 0)    # 단순 tuple
    two_colors: tuple[Color, Color] = (...)       # 중첩 구조
# NamedTuple은 중첩 구조로 해석됨
```

### Pydantic 지원
```python
from pydantic import BaseModel, Field

class Args(BaseModel):
    field1: str
    field2: int = Field(3, description="An integer field.")

tyro.cli(Args)
```

### attrs 지원
```python
import attr

@attr.s
class Args:
    field1: str = attr.ib()
    """A string field."""
    field2: int = attr.ib(factory=lambda: 5)
```

### msgspec 지원
```python
import msgspec

class Args(msgspec.Struct):
    field1: str
    field2: int = 5
```

### ml_collections 지원
```python
from ml_collections import ConfigDict, FrozenConfigDict, FieldReference

def get_config() -> FrozenConfigDict:
    config = ConfigDict()
    hidden_ref = FieldReference(128)
    config.hidden_dim = hidden_ref
    config.network = ConfigDict()
    config.network.policy_dim = hidden_ref      # 레퍼런스 공유
    config.network.value_dim = hidden_ref * 2   # 연산도 가능
    return FrozenConfigDict(config)

def train(config: FrozenConfigDict = get_config()) -> None: ...
tyro.cli(train)
# --config.hidden-dim 변경 시 레퍼런스 참조 필드 모두 반영
```

---

## 3. Subcommands (서브커맨드)

### 기본: Union 타입이 서브커맨드
```python
from __future__ import annotations
import dataclasses, tyro

@dataclasses.dataclass
class Checkout:
    """Checkout a branch."""
    branch: str

@dataclasses.dataclass
class Commit:
    """Commit changes."""
    message: str

cmd = tyro.cli(Checkout | Commit)
# $ python cmd.py checkout --branch main
# $ python cmd.py commit --message hello
```

### 함수 인수의 서브커맨드
```python
def main(
    shared_arg: int,
    cmd: Checkout | Commit = Checkout(branch="default"),  # 기본값 설정 가능
):
    ...
tyro.cli(main)
# ⚠️ shared_arg는 서브커맨드 앞에 와야 함 (또는 CascadeSubcommandArgs 사용)
# $ python main.py --shared-arg 100 cmd:commit --cmd.message 'hello'
```
- `tyro.conf.AvoidSubcommands`: Union을 서브커맨드로 변환하지 않음

### 다중 서브커맨드 (순차적)
```python
def train(
    dataset: Mnist | ImageNet = Mnist(),
    optimizer: Adam | Sgd = Adam(),
) -> None: ...

tyro.cli(train, config=(tyro.conf.CascadeSubcommandArgs,))
# CascadeSubcommandArgs: 인수를 더 유연하게 섞어 쓸 수 있음
# $ python train.py dataset:image-net optimizer:sgd --optimizer.learning-rate 1e-3
```

### 데코레이터 기반 (click 스타일)
```python
from tyro.extras import SubcommandApp

app = SubcommandApp()

@app.command
def greet(name: str, loud: bool = False) -> None:
    """Greet someone."""
    ...

@app.command(name="addition")
def add(a: int, b: int) -> None:
    """Add two numbers."""
    ...

app.cli()
# $ python app.py greet --name Alice --loud
```

### 함수 딕셔너리에서 서브커맨드
```python
tyro.extras.subcommand_cli_from_dict({
    "checkout": checkout_fn,
    "commit": commit_fn,
})
```

### 중첩 서브커맨드 (그룹화)
```python
from typing_extensions import Annotated

Remote = Annotated[
    Push | Pull,
    tyro.conf.subcommand(name="remote", description="Remote operations."),
]

cmd = tyro.cli(Checkout | Commit | Remote)
# $ python cmd.py remote push --remote origin
```

---

## 4. Overriding Configs (설정 오버라이드)

### `default=`로 기본값 오버라이드
```python
args = tyro.cli(
    Args,
    default=Args(
        string="default string",
        reps=tyro.MISSING,      # MISSING: CLI에서 필수로 만들기
    ),
)
# ⚠️ __post_init__이 있으면 두 번 호출되므로 주의
```

### YAML 설정 오버라이드
```python
import yaml, tyro

default_config = yaml.safe_load(yaml_str)
overridden = tyro.cli(dict, default=default_config)
# 중첩 dict를 --key.subkey 형태로 오버라이드
```

### 베이스 설정 선택 (`overridable_config_cli`)
```python
default_configs = {
    "small": ("Small experiment.", ExperimentConfig(dataset="mnist", ...)),
    "big":   ("Big experiment.",   ExperimentConfig(dataset="imagenet-50", ...)),
}

config = tyro.extras.overridable_config_cli(default_configs)
# $ python cfg.py small --seed 42
# $ python cfg.py big --num-layers 16
```

---

## 5. Generics (제네릭)

### Python 3.12+ 문법
```python
@dataclasses.dataclass
class Point3[ScalarType: (int, float)]:
    x: ScalarType; y: ScalarType; z: ScalarType

@dataclasses.dataclass
class Args[ShapeType]:
    shape: ShapeType

tyro.cli(Args[Triangle])
```

### Python <3.12 (TypeVar/Generic)
```python
from typing import Generic, TypeVar

ScalarType = TypeVar("ScalarType", int, float)

@dataclasses.dataclass
class Point3(Generic[ScalarType]):
    x: ScalarType; y: ScalarType; z: ScalarType

tyro.cli(Args[Triangle])
```

### 제네릭 서브커맨드
```python
@dataclasses.dataclass
class Experiment[OptimizerT: (Adam, Sgd)]:
    path: Path
    opt: OptimizerT

tyro.cli(Experiment[Adam] | Experiment[Sgd])
# $ python exp.py experiment-adam --path /tmp --opt.lr 1e-3
```

---

## 6. Custom Constructors (커스텀 생성자)

### 간단한 커스텀 생성자 (`tyro.conf.arg(constructor=...)`)
```python
import numpy as np
from typing_extensions import Annotated

def construct_array(
    values: tuple[float, ...],
    dtype: Literal["float32", "float64"] = "float64"
) -> np.ndarray:
    return np.array(values, dtype=...)

def main(
    array: Annotated[np.ndarray, tyro.conf.arg(constructor=construct_array)],
) -> None: ...
# --array.values 1 2 3 --array.dtype float32
```

### Primitive 어노테이션 방식
```python
import json
from typing_extensions import Annotated

JsonDict = Annotated[
    dict,
    tyro.constructors.PrimitiveConstructorSpec(
        nargs=1,
        metavar="JSON",
        instance_from_str=lambda args: json.loads(args[0]),
        is_instance=lambda inst: isinstance(inst, dict),
        str_from_instance=lambda inst: [json.dumps(inst)],
    ),
]

def main(data: JsonDict, extra: JsonDict = {"default": None}) -> None: ...
# --data '{"key": "value"}'
```

### ConstructorRegistry (전역 규칙)
```python
custom_registry = tyro.constructors.ConstructorRegistry()

# Primitive 규칙 (단일 인수로 파싱)
@custom_registry.primitive_rule
def _(type_info: tyro.constructors.PrimitiveTypeInfo):
    if type_info.type != dict[str, Any]:
        return None
    return tyro.constructors.PrimitiveConstructorSpec(...)

# Struct 규칙 (여러 필드로 분해)
@custom_registry.struct_rule
def _(type_info: tyro.constructors.StructTypeInfo):
    if type_info.type != MyClass:
        return None
    default = type_info.default  # MISSING or instance
    return tyro.constructors.StructConstructorSpec(
        instantiate=MyClass,
        fields=(
            tyro.constructors.StructFieldSpec(name="x", type=int, default=..., helptext="..."),
        ),
    )

tyro.cli(main, registry=custom_registry)
```

---

## 7. PyTorch / JAX

### 분산 학습 (출력 억제)
```python
# console_outputs=False: helptext/에러 메시지 출력 억제
args = tyro.cli(Args, console_outputs=accelerator.is_main_process)  # HuggingFace
args = tyro.cli(Args, console_outputs=(rank == 0))                   # PyTorch DDP
args = tyro.cli(Args, console_outputs=trainer.is_global_zero)        # PL
```

### JAX/Flax 통합
```python
from flax import linen as nn

class Classifier(nn.Module):
    layers: int
    units: int = 32

def train(model: Classifier, num_iterations: int = 1000) -> None:
    """Args:
        model: Model to train.
    """

tyro.cli(train)
# Flax nn.Module도 dataclass처럼 필드 파싱됨
```

---

## 주요 API 요약

| 항목 | 코드 |
|------|------|
| 기본 진입점 | `tyro.cli(type_or_fn, default=..., config=(...,), registry=...)` |
| 필수값 마커 | `tyro.MISSING` |
| 포지셔널 | `tyro.conf.Positional[T]` |
| 고정값 (변경 불가) | `tyro.conf.Fixed[T]` |
| 인수 설정 | `tyro.conf.arg(name=, metavar=, help=, aliases=[], constructor=)` |
| 플래그 변환 끄기 | `tyro.conf.FlagConversionOff` (config 인수로) |
| 서브커맨드 설정 | `tyro.conf.subcommand(name=, description=)` (Annotated 내) |
| 서브커맨드 회피 | `tyro.conf.AvoidSubcommands` |
| 인수 인터리빙 | `tyro.conf.CascadeSubcommandArgs` |
| 카운터 | `tyro.conf.UseCounterAction[int]` |
| Python 리터럴 구문 | `tyro.conf.UsePythonSyntaxForLiteralCollections[T]` |
| 베이스 설정 선택 | `tyro.extras.overridable_config_cli(dict)` |
| 함수 딕셔너리 CLI | `tyro.extras.subcommand_cli_from_dict(dict)` |
| 데코레이터 앱 | `tyro.extras.SubcommandApp()` |
| 커스텀 레지스트리 | `tyro.constructors.ConstructorRegistry()` |

## 명명 규칙

- Python의 `snake_case` 필드명 → CLI에서 `--kebab-case` 플래그
- 중첩 구조 → `.`으로 구분 (`--opt.learning-rate`)
- 서브커맨드 이름 → 클래스/함수명에서 자동 생성 (CamelCase → kebab-case)
- 함수 인수가 여럿이고 서브커맨드가 있으면 → `{arg_name}:{type_name}` 형태 (예: `cmd:checkout`)
