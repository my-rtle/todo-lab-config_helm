# todo-lab-config_helm (my-rtle)

`getting-started-todo-app-gemini-agent` 앱을 Argo CD로 GKE에 배포하는 Helm Config 저장소입니다(클라우드컴퓨팅 기말 과제 HW5).

- 바탕 자료
  - 교수님 저장소 `cstpeace0191/todo-lab-config_helm`을 참조했습니다.
  - 이미지 이름이 같은 `cstpeace0191/todo-app-claude-agent-config_helm`(커밋 a5030cc)의 파일을 가져와 내 환경에 맞게 고쳤습니다.
  - 히스토리는 새로 시작했습니다.
- 앱 이미지(CI가 같은 `:<커밋 SHA>`를 두 레지스트리에 push)
  - dev·stg: `ghcr.io/my-rtle/todo-gemini-agent-workflow` (차트 기본값, App 저장소 CI의 `env.IMAGE`와 같음)
  - prod: `asia-northeast3-docker.pkg.dev/dahyun-woo-w4-261015-257e/dahyunwoo-repo/todo-gemini-agent-workflow` (`envs/prod/values.yaml`에서 override)
- 구조
  - `charts/todo-app/`: 공통 차트. SQLite(emptyDir `/data`), AI 기능 끔, non-root
  - `envs/<env>/values.yaml`: 환경별 차이(이미지 태그, prod는 LoadBalancer)
  - `argocd/`: AppProject `todo`, ApplicationSet `todo-helm`(앱 `todo-app-gemini-agent-helm-<env>`, 네임스페이스 `todo-app-gemini-agent-<env>`), 정리 Hook용 RBAC
- 원본과 다른 점
  - stg·prod의 PostSync 정리 Hook(`cleanup.removeEnvs`)을 껐습니다. Hook 이미지 `alpine/k8s:1.33.13`과 GKE 1.36의 버전 차이 때문입니다.
  - `notifications-cm.yaml`은 쓰지 않습니다.

## 적용 순서

```bash
kubectl apply -f argocd/env-cleanup-rbac.yaml -f argocd/project.yaml -f argocd/applicationset.yaml
argocd app list                                   # dev 자동 Sync, stg·prod 는 수동
argocd app sync todo-app-gemini-agent-helm-prod
kubectl get svc todo-app -n todo-app-gemini-agent-prod   # EXTERNAL-IP
```
