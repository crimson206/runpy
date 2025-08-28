# Miniature

Git 저장소를 통해 패키지를 로드, 퍼블리시, 관리할 수 있는 Python 패키지 관리 시스템입니다.

## 주요 기능

- **저장소 캐싱**: `~/.miniature/cache`에 저장소를 로컬 캐싱하여 빠른 액세스
- **버전 관리**: 시맨틱 버저닝, 최신 태그, 버전 제약 조건 지원
- **유연한 설정**: pkg.json (dependencies 배열 포함), repotree.json/miniature.json 등 여러 형식 지원
- **브랜치 기반 버저닝**: 브랜치별 태그 생성 (예: `dev/v2.0.2`)
- **CLI 인터페이스**: runpycli를 사용한 완전한 기능의 커맨드라인 인터페이스
- **Windows 파일시스템 지원**: WSL에서 git filemode 이슈 자동 감지 및 수정

## 설치

```bash
# 패키지 설치
pip install miniature

# 개발 모드 설치
pip install -e .

# 필수 의존성 (pyproject.toml에 모두 명시되지 않음)
pip install pyshell packaging runpycli gitpython
```

## 빠른 시작

### CLI 사용법

```bash
# 저장소에서 패키지 로드
miniature load --repo https://github.com/user/repo --version latest --target-dir ./my-package

# 설정 파일에서 패키지 로드
miniature load-from-file --config-file pkg.json

# 패키지 퍼블리시
miniature publish --message "Update package" --push

# 캐시 관리
miniature cache-list
miniature cache-clear
miniature cache-path https://github.com/user/repo

# Git filemode 수정 (Windows/WSL)
miniature fix-filemode ./repo
```

### Python API

```python
from miniature import load_pkg, publish_pkg, RepositoryCache

# 패키지 로드
result = load_pkg(
    repo="https://github.com/user/repo",
    version=">=1.0.0",
    target_dir="./my-package",
    use_symlink=True
)

# 패키지 퍼블리시
result = publish_pkg(
    pkg_dir="./my-package", 
    commit_message="Update package",
    tag=True,
    push=True
)

# 저장소 캐시 사용
cache = RepositoryCache()
repo_path = cache.get_repo("https://github.com/user/repo", branch="main")
```

## 설정 파일 형식

### 1. pkg.json (dependencies 배열 포함)

```json
{
  "name": "my-project",
  "version": "1.0.0",
  "dependencies": [
    {
      "pkgName": "utils",
      "domain": "https://github.com/",
      "repoName": "myorg/utils",
      "branch": "main",
      "localDir": "libs/utils",
      "version": ">=1.0.0",
      "customConfig": {
        "install": "pip install -e ."
      }
    }
  ]
}
```

### 2. repotree.json / miniature.json

중앙 설정 파일로, 프로젝트의 모든 패키지 의존성을 관리합니다:

```json
{
  "miniatures": [
    {
      "pkgName": "package-name",
      "domain": "https://github.com/",
      "repoName": "user/repo",
      "branch": "main", 
      "localDir": "packages/package-name",
      "loaded": true,
      "version": "1.0.0"
    }
  ]
}
```

### 3. 레거시 packages 형식 (하위 호환성)

```json
{
  "packages": {
    "package-name": {
      "db-repo": "https://github.com/user/repo",
      "root-dir": "path/to/package",
      "version": "1.0.0",
      "target-dir": "local/package"
    }
  }
}
```

## 패키지 정의 필드

- `pkgName`: 패키지 이름 (필수)
- `domain`: Git 서비스 도메인 (예: "https://github.com/")
- `repoName`: 저장소 경로 (예: "user/repo")
- `branch`: 사용할 Git 브랜치 (기본값: 저장소의 기본 브랜치)
- `localDir`: 패키지를 로드할 로컬 디렉토리 (필수)
- `version`: 버전 지정 (정확한 버전, "latest", 또는 ">=1.0.0" 같은 제약)
- `loaded`: 이 패키지를 로드할지 여부 (repotree.json에서만 사용)
- `customConfig`: 선택적 커스텀 설치/빌드 명령
- `pkgType`: 패키지 타입 (예: "python", "node" 등)

**참고**: `pathName`은 더 이상 사용되지 않습니다. 전체 저장소가 로드됩니다.

## 핵심 모듈

### load.py
- `load_pkg()`: Git 저장소에서 단일 패키지 로드
- `load_pkgs_from_file()`: 설정 파일에서 배치 로드
- 버전 제약 및 심링크 생성 지원

### publish.py
- `publish_pkg()`: 자동 태깅 및 푸시로 패키지 퍼블리시
- `publish_from_config()`: 설정에서 배치 퍼블리시
- 캐시로 복사, 커밋, 푸시 처리

### cache.py
- `RepositoryCache`: 로컬 저장소 캐시 관리
- 성능을 위한 자동 shallow 클로닝
- 브랜치별 캐싱 지원

### tag.py
- `create_tag()`: 브랜치 인식 버전 태그 생성
- `delete_tag()`: 로컬 및 원격에서 태그 제거
- 브랜치 기반 버저닝 (예: dev 브랜치의 경우 `dev/v2.0.0`)

### cli.py
- runpycli를 사용한 전체 CLI 인터페이스
- 색상 출력이 있는 풍부한 포맷팅
- 모든 명령에 대한 포괄적인 도움말

## 고급 기능

### 저장소 캐싱

저장소 캐시는 더 빠른 액세스를 위해 `~/.miniature/cache/`에 클론된 저장소를 저장합니다:

```python
from miniature.cache import get_cache

cache = get_cache()
# 캐시된 저장소를 가져오거나 존재하지 않으면 클론
repo_path = cache.get_repo("https://github.com/user/repo")
```

### 브랜치 기반 버저닝

기본이 아닌 브랜치의 경우 브랜치 이름이 포함된 태그가 생성됩니다:
- 기본 브랜치: `v1.0.0`
- 기능 브랜치: `feature/v1.0.0`
- 개발 브랜치: `dev/v1.0.0`

### Windows 파일시스템 지원

WSL에서 Windows 파일시스템으로 작업할 때 git filemode 이슈를 자동으로 감지하고 수정합니다:

```python
from miniature.utils import fix_git_filemode

# 저장소에 대한 filemode 수정
fix_git_filemode("/mnt/c/repos/my-repo")
```

## 오류 처리

모든 함수는 구조화된 딕셔너리를 반환합니다:

```python
{
    "success": bool,
    "message": str,
    # 작업별 추가 필드
    "data": {...}  # 선택적 작업별 데이터
}
```

## 개발

### 테스트 실행

```bash
# 테스트 의존성 설치
pip install pytest allure-pytest

# 모든 테스트 실행
pytest

# 특정 테스트 파일 실행
pytest tests/test_load_bdd.py

# Allure 리포팅과 함께 실행
pytest --alluredir=allure-results
allure serve allure-results
```

### 테스트 철학

- 실제 Git 작업을 포함한 통합 테스트에 집중
- BDD (Behavior-Driven Development) 스타일 사용
- 모킹 최소화 - 실제 상황 시뮬레이션
- 테스트는 `test_given_X_when_Y_then_Z` 패턴을 따름

## 라이선스

[라이선스 정보]

## 기여

[기여 가이드라인]