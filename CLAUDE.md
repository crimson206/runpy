# CLAUDE.md

이 파일은 Claude Code (claude.ai/code)가 이 저장소의 코드로 작업할 때 지침을 제공합니다.

## 프로젝트 개요

Miniature는 로컬 Git 저장소를 관리하고 버전 태깅으로 패키지를 퍼블리시하는 Python 패키지입니다. Git 저장소에서 버전 제어와 함께 패키지를 로드하고 자동 태깅으로 패키지를 퍼블리시하는 기능을 제공합니다.

## 필수 명령어

### 테스트
```bash
# 모든 테스트 실행
pytest

# 특정 테스트 파일 실행
pytest tests/test_load.py

# 자세한 출력으로 실행
pytest -v
```

### 개발
```bash
# 개발 모드로 패키지 설치
pip install -e .

# 의존성과 함께 설치
pip install pyshell packaging runpycli gitpython
```

### CLI 사용법
```bash
# CLI 사용
miniature --help

# 저장소에서 패키지 로드
miniature load --repo https://github.com/user/repo --version latest

# 설정 파일에서 로드
miniature load-from-file --config-file pkg.json

# 패키지 퍼블리시
miniature publish --message "Update package"

# 캐시 관리
miniature cache-list
miniature cache-clear
```

## 아키텍처

### 핵심 모듈
- **`src/miniature/load.py`**: 패키지 로딩 기능
  - `load_pkg()`: 로컬 Git 저장소에서 단일 패키지 로드
  - `load_pkgs_from_file()`: 설정에서 배치 로드
  
- **`src/miniature/publish.py`**: 패키지 퍼블리싱 기능  
  - `publish_pkg()`: 선택적 태깅/푸시로 패키지 퍼블리시
  
- **`src/miniature/push.py`**: Git push 작업
  - `push_pkg()`: 패키지 변경사항을 저장소에 푸시
  
- **`src/miniature/tag.py`**: Git 태깅 기능
  - `create_tag()`: 브랜치 기반 버전 태그 생성 및 관리
  - `delete_tag()`: 태그 삭제

- **`src/miniature/cache.py`**: 저장소 캐시 관리
  - `RepositoryCache`: Git 저장소의 로컬 캐시 관리
  - `get_cache()`: 글로벌 캐시 인스턴스 가져오기

- **`src/miniature/models.py`**: 데이터 모델
  - `PackageDefinition`: 패키지 정의 모델
  - `PkgJson`: pkg.json 파일 모델
  - `RepotreeConfig`: repotree.json/miniature.json 설정 모델

- **`src/miniature/cli.py`**: runpycli를 사용한 CLI 인터페이스
  - 모든 주요 함수를 CLI 명령으로 노출

### 설정 파일
1. **`pkg.json`**: 새로운 형식의 패키지 메타데이터 (dependencies 배열 포함)
2. **`repotree.json/miniature.json`**: 중앙 패키지 관리 설정
3. **캐시**: 저장소 캐싱을 위한 `~/.miniature/cache/`

### 주요 디자인 패턴
- 모든 함수는 `success`, `message`, 관련 데이터를 포함한 구조화된 딕셔너리 반환
- gitdbs.json 설정을 대체하는 저장소 캐싱 시스템
- 정확한 버전, "latest", 시맨틱 버전 제약 지원
- 쉘 명령 대신 GitPython을 사용한 Git 작업
- runpycli로 제로 설정 명령 노출을 위한 CLI 통합
- 현재 브랜치는 `miniature-json`, 메인 브랜치는 `main`

## 중요 사항
- 의존성: `runpycli`, `pyshell`, `packaging`, `gitpython`
- 성능 향상을 위한 저장소 캐싱 시스템
- 하위 호환성을 위한 여러 설정 형식 지원
- runpycli를 사용한 CLI 통합
- **`pathName`은 더 이상 사용되지 않음** - 전체 저장소가 로드됨
- **`localDir`는 필수** - 패키지를 로드할 위치 지정

## 설정 형식

### 새로운 pkg.json 형식 (dependencies 포함)
```json
{
  "name": "project-name",
  "version": "1.0.0",
  "dependencies": [
    {
      "pkgName": "package-name",
      "domain": "https://github.com/",
      "repoName": "user/repo",
      "branch": "main",
      "localDir": "local-directory",
      "version": ">=1.0.0"
    }
  ]
}
```

### repotree.json/miniature.json 형식 (중앙 설정)
```json
{
  "miniatures": [
    {
      "pkgName": "package-name",
      "domain": "https://github.com/",
      "repoName": "user/repo",
      "branch": "main",
      "localDir": "local-directory",
      "loaded": true
    }
  ]
}
```

## 테스트 작성 가이드라인

이 프로젝트의 테스트를 작성할 때 다음 원칙을 따르세요:

1. **통합 테스트에 Allure 사용** - Allure 리포팅으로 통합 테스트에 집중
2. **모킹 최소화** - 모킹을 피하고 실제 상황을 시뮬레이션
3. **bare Git 저장소 사용** - 실제 Git 테스트를 위해 bare 저장소 생성 및 정리
4. **유연한 테스트 작성** - 구현 세부사항이 아닌 핵심 기능만 테스트
5. **메인 함수를 테스트용으로 수정하지 않기** - 테스트를 위해 메인 함수를 변경하지 않음

### 테스트 구조
- BDD (Behavior-Driven Development) 스타일의 서술적 메소드 이름 사용
- 테스트 메소드는 `test_given_X_when_Y_then_Z` 패턴을 따름
- 통합 테스트는 실제 저장소로 실제 Git 작업을 테스트해야 함

## 구현 노트

- 프로젝트는 쉘 작업을 위해 `pyshell` 라이브러리 사용 (표준 subprocess가 아님)
- `pyshell`과 `packaging` 의존성은 필수지만 pyproject.toml에 모두 나열되지 않음
- 테스트 설정은 pytest와 함께 BDD 스타일 테스트 사용
- 현재 린팅이나 포맷팅 설정이 없음

## 최근 변경사항
- gitdbs.json을 대체하는 저장소 캐시 시스템으로 업데이트
- runpycli로 CLI 인터페이스 추가
- 기본 대상 디렉토리를 현재 디렉토리 대신 저장소 이름 사용으로 수정
- dependencies 배열이 있는 새로운 pkg.json 형식 지원
- 기존 설정 형식과의 하위 호환성
- 브랜치 기반 태깅 지원 (예: dev 브랜치의 경우 `dev/v2.0.0`)

## 중요 지침
- 유연성을 유지하기 위해 테스트에서 구체적인 구현 세부사항을 확인하지 마세요
- 파일 경로보다는 성공/실패 상태에 집중하세요
- 라이브러리가 발전할 수 있도록 테스트를 너무 엄격하게 만들지 마세요