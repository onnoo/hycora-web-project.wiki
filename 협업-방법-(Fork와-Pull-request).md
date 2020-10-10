# 협업 방법 (Fork와 Pull request)

collaborator 권한 없이 contributor로써 프로젝트에 협업할 수 있는 방법을 제가 알고있는 만큼 설명합니다. 동아리 내에서 GitHub를 통한 협업 시 참고 바랍니다.

설명 중 잘못된 설명이 있을 수 있으며, 더 나은 협업 방법이 있다면 다른 동아리원들에게 적극적으로 알려주세요.

## Fork

collaborator 권한이 없다면 다른 사람의 저장소를 변경할 수 있는 권한이 없습니다. 대신에 pull request 요청을 통해 자신이 수정한 코드를 그 사람의 저장소에 pull을 요청할 수 있습니다. 자신의 pull request가 승인되어 merge가 된다면, 당신은 그 저장소의 contributor가 됩니다.



Pull request는 한 branch에서 다른 branch로의 병합을 요청한다고 생각하시면 됩니다. 즉, 동일한 저장소 내의 branch 간에서도 가능하고, 서로 다른 저장소의 branch 사이에서도 가능합니다. 여기서는 서로 다른 저장소 간의 pull request를 가정하겠습니다.



GitHub에서는 다른 사람의 저장소를 포크로 찍듯이 가져올 수 있는데, 이를 Fork라고 합니다. Fork를 하는 방법은 저장소의 우측 상단 Badge 중에서 Fork 버튼을 누르면 자신 계정의 저장소에 추가됩니다.

Fork를 통해 가져온 저장소는 자유롭게 코드 수정을 반영할 수 있습니다. 작업을 위해서 fork된 저장소를 로컬로 clone합니다. 지금부터는 pull request를 고려한다면 branch를 잘 살펴봐야 합니다.

## Branch

Git에서 처음 저장소를 생성하면, master(main) branch가 default branch로 만들어집니다. 여러 프로젝트에서는 이 branch들을 통한 협업을 위해 몇 개의 branch들을 정의합니다.

* master : 소프트웨어(어플리케이션)이 실제로 배포가 되는 릴리즈를 관리합니다.
* develop : 다음 릴리즈를 위한 개발이 진행되는 branch입니다.
* feature-{feature_name} : develop로부터 뻗어나와 실제 코드 수정이 이루어지는 branch입니다.

작업을 진행하기 위해서는 **최신 develop branch로부터 뻗어나오는 feature branch를 만듭니다.** 그리고 해당 branch로 checkout 하여 코드를 수정하고 commit을 작성합니다. commit을 작성하는 규칙도 있지만 여기서는 언급하지 않겠습니다. feature branch를 만든다는 것을 기억해 주세요. 

로컬 저장소에서 commit을 작성하고 작업을 마쳤다면, 만들었던 **feature branch를 clone을 해왔던 자신의 origin 저장소로 push를 합니다.**

> Fork의 대상이 되는 저장소를 upstream, Fork로 가져온 저장소를 origin 이라고 합니다.

그렇다면, 자신의 GitHub 저장소에 featue branch를 확인할 수 있습니다.

## Pull request

남은 것은 *origin: feature branch*로부터 *upstream: develop branch*로 pull request입니다. 상단 pull request 메뉴로 들어가서 **new pull request**로 진입합니다.

상단에 보면 pull request의 방향이 나타나는데, upstream의 develop을 대상으로 합니다.

> * head repository: {자신의 닉네임}/hycora-web-project
>   * compare: feature-{feature_name}
> * base repositiory: onnoo/hycora-web-project
>   * base: develop

이렇게 pull request를 작성하여 upstream 측에서 merge를 한다면, upstream의 develop은 origin의 develop보다 1개 커밋 수가 앞서게 됩니다. 이때, 로컬 저장소에서 upstream의 develop으로부터 merge를 하면 Fast-Forwarding을 통해 문제없이 병합이 가능합니다.