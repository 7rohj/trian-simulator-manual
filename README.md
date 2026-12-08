# 군중이동 시뮬레이터 사용자 매뉴얼

기존 `hwpx-saas-guide`에서 **MkDocs Material 테마, CSS, GitHub Actions 배포 구조를 재사용**했습니다. 문서 내용과 메뉴만 새 프로젝트로 구분했습니다.

## 파일별 역할

- `mkdocs.yml`: 사이트 제목, Material 테마, 왼쪽 메뉴 `nav`, 각 Markdown 경로 연결
- `docs/index.md`: 홈 페이지
- `docs/**/*.md`: 실제 각 매뉴얼 페이지
- `docs/stylesheets/extra.css`: 기존 AutoHWPX 매뉴얼의 CSS **변경 없이 복사**
- `docs/images/`: 스크린샷 자산
- `.github/workflows/docs.yml`: `main`에 push하면 `gh-pages` 브랜치로 빌드/배포
- `site/`: 빌드 출력 폴더(이 패키지에는 포함하지 않음, 직접 수정하지 않음)

## 로컬 실행

```bash
python -m pip install mkdocs mkdocs-material
mkdocs serve
```

브라우저 `http://127.0.0.1:8000` 방문.

## 새 페이지 만들기

1. `docs/analysis/example.md` 작성
2. `mkdocs.yml`의 `nav:`에 `- "새 메뉴": analysis/example.md` 추가
3. `mkdocs serve`로 확인한 뒤 GitHub에 push

## GitHub Pages 배포

1. 새 Public 저장소에 파일 올리기 (최상위에 `mkdocs.yml` 배치)
2. Settings → Pages → Build and deployment → Source: **Deploy from a branch**
3. Branch: **gh-pages**, Folder: **/(root)** 설정 (첫 Actions 배포로 브랜치 생성 후 선택 가능)
4. Settings → Actions → General에서 워크플로 권한 확인; 필요 시 **Read and write permissions** 허용
5. `main`에 push하면 `.github/workflows/docs.yml`이 `mkdocs gh-deploy --force` 실행

새 저장소는 자체 GitHub Pages 주소를 사용합니다. 도메인과 repo URL은 확정되면 `mkdocs.yml`에 입력하세요.

## 주의

`.git/`과 예전 `site/` 결과물은 포함하지 않았습니다. 기존 HWPX 저장소를 덮어쓰지 마세요.
