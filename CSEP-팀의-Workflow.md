_이 페이지는 CSEP 팀의 Workflow를 통일하기 위해 작성되었습니다._

# WorkFlow
## **작업 시작 전**
### 1. 기획 회의 및 팀원 별 업무 할당
- `슬랙` 또는 `대면`으로 진행합니다.

<br>

### 2. Issue 등록
- Issue는 업무를 시작하기 전 반드시 끊어야하는 티켓과 같은 개념입니다. 
<img width="70%" src="https://github.com/PNU-CSEP/CSEP/assets/101303791/b73bb619-c05b-4309-af00-13a0fba5ab73"/>


**이미지의 절차에 맞게 이슈를 등록해주세요.**

1. [Issue 컨벤션](https://github.com/PNU-CSEP/CSEP/wiki/CSEP-%ED%8C%80%EC%9D%98-Convention#issue)에 맞추어 `Issue 제목`을 작성합니다.
2. `Issue 내용`을 작성합니다.
3. `할당자(Assignees)`를 등록합니다.
4. `라벨`을 설정합니다.
5. `프로젝트`를 CSEP으로 설정합니다.
6. Issue를 등록합니다. 
<br>

### 3. Issue와 대응하는 원격 브랜치 생성
<div style="display: flex">
<img width="50%" src="https://github.com/PNU-CSEP/CSEP/assets/101303791/29737274-bec5-458b-bb89-73c5fd7726aa"/>
<img width="50%" src="https://github.com/PNU-CSEP/CSEP/assets/101303791/11a0dfcc-6454-4ce5-9775-ebd3f9a22c72"/>
</div>

- Issue와 브랜치를 자동으로 매핑하기 위해 등록한 이슈의 `Create a branch`를 선택합니다.
- 해당 모달창에 들어오면 Issue 제목을 바탕으로 브랜치 이름이 자동생성됩니다. **Issue 번호 앞에 `#`만 붙여주세요**.
- 확인해야하는 사항들을 확인하고 브랜치를 생성합니다.
<br>

## **작업 중**
- 원격 브랜치를 로컬 브랜치로 가져와서 각자 작업합니다.
- [커밋 컨벤션](https://github.com/PNU-CSEP/CSEP/wiki/CSEP-%ED%8C%80%EC%9D%98-Convention#commit)을 지켜서 작업해주세요.

<br>

## **작업 이후**
- 각자의 기능 개발 브랜치에서 develop 브랜치에 Pull Request를 합니다.
- develop에 Merge 시 빌드 테스트용 Action이 실행됩니다.
- Action이 종료되면 **Squash and Merge**를 선택하여 병합합니다.(중요!)