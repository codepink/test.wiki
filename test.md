# 당신의 API 문서는 안녕하신가요?

이 글을 읽고 있을 개발자라면 적어도 한 번쯤 API 문서를 작성해 본 경험이 있으리라 생각한다. "오전까지 100개 함수에 대한 API 문서를 만들어주세요."라는 업무가 주어졌다고 가정해보자. 이때 어떤 그림이 그려지는가? 워드 또는 엑셀을 실행하고, 테이블을 추가하고, 소스 코드를 들여다보며 열심히 API 정보를 입력하고 있는 모습이 떠올랐는가? 문서화 도구를 사용해 보았고 문서화 도구가 주는 이점을 잘 알고 있는 이들이라면, 이런 상상은 절대 하고 싶지 않을 것이다.

여기서 말하는 **문서화 도구**는 무엇일까? 문서화 도구(Documentation Generator)란, 소스 파일에 작성된 주석을 파싱하여 클래스, 메서드 등 API 정보를 HTML 문서로 생성해주는 도구를 지칭한다. 개발 중인 코드에 주석이 잘 작성되어 있다면, 문서화 도구가 제공하는 명령어 한 줄만으로 *불필요한 핸드메이드 작업* 을 피할 수 있다. 자바의 [Javadoc](https://docs.oracle.com/javase/8/docs/technotes/tools/windows/javadoc.html), 파이썬의 [Sphinx](http://www.sphinx-doc.org/en/master/) 등이 문서화 도구에 해당한다. 당연히 자바스크립트를 위한 문서화 도구도 존재한다. 잘 알려진 자바스크립트 문서화 도구로는 [JSDoc](https://github.com/jsdoc/jsdoc)이 있다.

NHN FE개발랩에서는 이러한 문서화 도구를 적극적으로 사용해 왔다. JSDoc 기본 템플릿을 커스터마이징 한 [TOAST UI JSDoc Template](https://github.com/nhn/tui.jsdoc-template)를 개발하기도 했으며, 이 모듈을 사용해 TOAST UI 제품의 API 문서를 만들었다. 그리고 최근에는 새 문서화 도구인 [TOAST UI Doc](https://github.com/nhn/toast-ui.doc)을 출시하게 되었다. TOAST UI Doc은 기존의 TOAST UI JSDoc Template와 닮은 듯 보이지만, *개발 및 관리 관점에서 더 나은* 자바스크립트 문서화 도구를 만들기 위한 목적으로 시작된 프로젝트다. 이 글에서는 개발부터 출시되기까지의 과정, 사용된 기술, 사용 이점 등 TOAST UI Doc에 대한 전반적인 이야기를 다뤄보려고 한다. TOAST UI Doc이 자바스크립트 문서화 도구의 하나로 잘 자리 잡길 바라는 마음과 함께 이 글을 시작해보겠다.

## TOAST UI Doc 출시 과정

TOAST UI Doc이 출시되기 전까지, TOAST UI의 제품들은 API 문서를 생성할 때 TOAST UI JSDoc Template(이하 JSDoc Template)를 사용했었다. 아래 이미지는 API 문서가 생성되는 과정을 그려본 것이다.

![01-tui-jsdoc-template-structure](https://user-images.githubusercontent.com/4476469/67179395-242c1180-f411-11e9-9714-01033184fe72.png)

JSDoc Template는 문서화 도구가 아니라 'JSDoc 문서 템플릿'이다. JSDoc은 자바스크립트에서 주석을 파싱하고, 파싱된 데이터에 템플릿을 입혀 HTML 파일을 생성한다. [JSDoc 설정 파일에서 템플릿으로 `tui-jsdoc-template`을 지정](https://jsdoc.app/about-configuring-default-template.html)하면, [기본 템플릿](https://cancerberosgx.github.io/jsdoc-templates-demo/demo/default/Environment.html) 대신 [TOAST UI에서 개발한 템플릿](https://nhn.github.io/tui.jsdoc-template/latest/)를 사용하게 된다. JSDoc Template 데모 페이지에서 본 LNB(탭, 검색, 토글 메뉴 등), Examples 페이지 등은 JSDoc을 확장해 만든 추가 기능들이다.

JSDoc Template는 기본 템플릿보다 다양한 기능을 제공한다는 점에서 좋은 반응을 얻었지만(JSDoc 깃헙 리드미에 링크되기도 했다), *가독성이 떨어져서 API를 보기 힘들다* 는 의견이 종종 제보되었다. 우리는 이 문제를 해결하기 위해 JSDoc Template의 디자인을 개선하기로 했다.

### 이대로 사용해도 괜찮을까?

디자인 개선 작업을 진행하기 전, JSDoc Template를 살펴보았고 몇 가지 문제점들이 보였다. JSDoc 기본 템플릿을 확장한 형태다 보니 JSDoc 모듈 의존 코드가 많고 복잡했다. 그래서 기능을 추가하거나 변경할 때 JSDoc 동작 원리와 구조를 이해하기 위한 학습 비용이 컸다. 또한 JSDoc에서 [Taffy](http://taffydb.com/working_with_data.html) 타입의 파싱 데이터 처리, 템플릿 파일(`*.tmpl`)을 사용하는 구조는 JSDoc Template의 유지보수를 어렵게 만들었다.

결국 디자인보다 관리 이슈부터 먼저 해결해야 했고, 이 시점에 JSDoc의 대안이 될 수 있는 다른 도구들도 찾아보게 되었다. 자바스크립트 문서화 도구의 종류는 생각보다 꽤 많았다. 아래 이미지는 [자바스크립트 문서화 도구의 인기 순위를 비교](https://www.slant.co/topics/5104/~javascript-documentation-tools)한 것이다. (2018년 7월 기준 비교)

![02-rank-favorite](https://user-images.githubusercontent.com/4476469/67179396-24c4a800-f411-11e9-8287-b6c29cd8b4be.png)

부동의 1위는 JSDoc이였다. 이 랭킹 목록에서 JSDoc을 제외한 다른 도구들을 검토해보았지만, 다음 3가지 조건을 모두 만족하는 도구는 거의 없었다.

1. [JSDoc 주석](https://jsdoc.app)을 파싱할 수 있어야 한다.
2. 템플릿을 제공하며 확장 가능해야 한다.
3. 6개월 이내 커밋 활동이 있어야 한다.

[YUIDoc](https://github.com/yui/yuidoc), [ESDoc](https://github.com/esdoc/esdoc) 정도였지만 이 도구들마저도 JSDoc 등장과 함께 유명세를 잃어버린 것들이었다. 때마침 새로운 도구가 눈에 들어왔다. [npm 다운로드 수치를 비교한 지표](https://www.npmtrends.com/documentation-vs-esdoc-vs-jsdoc-vs-yuidocjs)를 살펴보던 중, [documentation.js](https://github.com/documentationjs/documentation)를 발견하게 되었다.

![03-rank-npm](https://user-images.githubusercontent.com/4476469/67179398-24c4a800-f411-11e9-916c-c60ca0ad4270.png)

### documentation.js의 발견

documentation.js는 우리가 찾고 있는 모든 조건을 만족했다. documentation.js에서 눈에 띄는 기능들은 다음과 같았다.

* ES5, ES2017, JSX, Vue, Flow 타입을 지원한다.
* JSDoc 파싱 데이터를 마크다운, JSON으로 제공한다.
* 노드 환경에서 사용할 수 있는 사용자 API를 제공한다.

기능 면에서 충분히 사용해 볼 가치가 있었다. 마지막 검토 사항으로, 템플릿을 어떤 방식으로 확장할지 테스트해 보았다. documentation.js의 [기본 템플릿](http://documentation.js.org/html-example)은 UI가 JSDoc Template와 유사한 형태로 구성되어 있어, 변경된 디자인을 적용하기에 쉬워 보였다. 하지만 검색, Examples 페이지 같은 추가 기능들은 documentation.js 템플릿에 맞춰 다시 개발을 해야 했다. 결국 JSDoc Template를 처음 만들 때와 같은 작업을 하는 셈이었다. 이미 다 만들어져 있는 기능들인데 디자인만 업데이트해서 쓸 것인가, 아니면 공수가 들더라도 다시 잘 만들어볼 것인가? 선택의 갈림길에 섰다.

### 랩퍼를 만들어보는건 어떨까?

*개발자의 소명* 에 따라 후자로 의견이 기울었지만, 단순히 템플릿에 기능만 추가한다고 해서 기존에 JSDoc Template가 가지고 있던 문제가 해결될 것 같지는 않았다. 컴포넌트 단위의 기능들도 더 쉽게 개발하고 싶었다. 위에서 소개한 documentation.js의 기능 중, JSDoc 파싱 데이터를 JSON으로 제공한다는 점에 주목했다. 파싱 데이터만 있다면, 다른 도구의 템플릿을 확장하는 방식을 사용하는 대신 독자적인 문서화 도구를 만들 수 있기 때문이다.

직접 템플릿을 만들고 문서를 생성할 수 있는 방법을 찾았다. 이때 **정적 사이트 생성기(Static Site Generator)** 가 떠올랐다. 정적 사이트는 정적 웹 페이지(Static Web Page)로 구성된 사이트 즉, HTML, CSS, JavaScript로만 만들어진 사이트를 말한다. 이 정적 사이트를 생성하는 도구가 정적 사이트 생성기다. 정적 사이트 생성기를 사용하면 문서화 도구처럼 HTML로 결과물을 얻을 수 있고 템플릿도 직접 개발할 수 있다. [깃헙 페이지(GitHub Pages)](https://pages.github.com/)에 익숙한 사람들이라면, 정적 사이트 생성기로 [Jekyll](https://jekyllrb.com/)을 많이 사용해보았을 것이다. 최근에는 다양한 정적 사이트 생성기가 오픈 소스로 제공되고 있다.

우리는 정적 사이트 생성기를 내장해 자바스크립트 API 문서를 생성할 수 있는 랩퍼(Wrapper)를 만들기로 했다. 랩퍼의 구조를 정리해보면 다음과 같다.

![04-wrapper-structure](https://user-images.githubusercontent.com/4476469/67179400-24c4a800-f411-11e9-9daf-cb089805e3e9.png)

## Gatsby와 함께

정적 사이트 생성기로 어떤 것을 사용할지 결정하는 일이 남았고, [Gatsby](https://www.gatsbyjs.org/)와 [Docusaurus](https://docusaurus.io)가 후보에 올랐다. 둘 다 컨트리뷰션이 굉장히 활발한 오픈 소스로, 템플릿을 만들 때 React를 사용하여 컴포넌트 개발이 가능하다. 또한 CLI 및 옵션 설정으로 페이지 생성과 배포가 쉬운 점이 공통된 장점으로 꼽힌다.

Docusaurus가 Gatsby 보다 문서 버전 관리 및 CI 설정이 용이해서 문서화 도구로 더 적합해 보였지만 UI 확장에 제한이 많았다. 예를 들어 LNB, 헤더는 리액트 컴포넌트로 개발하는 대신 옵션으로 설정해야 했다(여전히 _템플릿이 존재_ 했다). 그리고 가장 큰 문제는, 문서 내에서 사용되는 데이터가 마크다운만 가능하기 때문에 원하는 디자인으로 문서를 만들기 어렵다는 것이었다.

이에 반해 Gatsby는 우리가 구현하려는 기능들을 모두 가능하게 만들었다. 아래 이미지는 Gatsby의 워크플로우를 보여주는데, 정적 사이트 생성 과정은 다른 정적 사이트 생성기와 큰 차이가 없어 보이지만 사용된 기술 스택만큼은 그 어느 도구보다도 강력했다.

![11-gatsby](https://user-images.githubusercontent.com/4476469/67179409-25f5d500-f411-11e9-9127-d87ad08a150a.png)

(출처 : https://www.gatsbyjs.org/)

Gatsby를 사용했을 때 얻을 수 있는 이점들을 정리해보면 다음과 같았다.

#### SPA 개발

Gatsby를 사용하면 [GraphQL](https://graphql.org/)과 [React](https://reactjs.org/)로 SPA(Single Page Application) 개발이 가능하다. GraphQL은 데이터 소스로부터 데이터를 가져오는 역할을 하며, Gatsby에서 [GraphQL 쉽게 사용할 수 있는 방법을 제공](https://www.gatsbyjs.org/docs/static-query/)한다. 또한 React를 내장하고 있어 컴포넌트 개발이 가능하다. 일반적인 React 앱을 만들 때와 동일한 환경으로 개발할 수 있다.

#### 다양한 플러그인 지원

[Gatsby 플러그인](https://www.gatsbyjs.org/plugins/)을 사용하여 개발에 들어가는 공수를 줄여준다. 예를 들어, 코드 하이라이팅에 필요한 설정을 직접 하는 것이 아니라 [`gatsby-remark-prismjs`](https://www.gatsbyjs.org/packages/gatsby-remark-prismjs/) 플러그인을 설치하고 코드에서 바로 사용하기만 하면 된다.

#### 편리한 빌드 과정

[Gatsby는 CLI](https://www.gatsbyjs.org/docs/gatsby-cli/)를 제공하여 개발 및 빌드를 쉽게 할 수 있도록 도와준다. Gatsby는 Webpack을 사용해 정적 사이트를 생성하며, Webpack 설정 옵션이 내장되어 있어 사용하는 입장에서는 Gatsby 명령어만 실행하면 된다. 만약 세부 설정이 필요하다면 Gatsby에서 제공하는 설정 파일로 확장해서 사용할 수 있다. 데브 서버도 제공하여 로컬에서 실시간으로 사이트를 확인하며 개발할 수도 있다.

#### 정적 사이트로 배포

SPA로 개발된 사이트는 빌드되는 동안 접근할 수 있는 경로에 대해 서버 렌더링 된 페이지를 만들어낸다. 이런 과정으로 정적 사이트가 만들어지고, SPA를 지원하지 않는 깃헙 페이지에도 사용이 가능하다.

플러그인을 사용해 documentation.js에서 파싱한 데이터를 사용할 수 있고, React 컴포넌트로 템플릿을 만들어 하나의 앱으로 깔끔하게 관리할 수 있다는 점에서, Gatsby는 새 문서화 도구에 가장 적합해 보였고 내부에서 사용할 정적 사이트 생성기로 선택되었다.

### TOAST UI Doc의 시작

이로써 우리는 JSDoc Template를 대신할 새 문서화 도구를 만들게 되었고, TOAST UI Doc(패키지명: `@toast-ui/doc`)이라는 이름으로 프로젝트를 시작하게 되었다.

![05-@toast-ui:doc-structure](https://user-images.githubusercontent.com/4476469/67179402-24c4a800-f411-11e9-9756-9c732aeb2090.png)

## TOAST UI Doc을 사용해야 하는 이유

### 개선된 디자인으로 높은 가독성 제공

TOAST UI Doc이 만들어진 계기는 가독성 문제로 인한 디자인 개선에서 시작되었다. 아래 이미지는 [TOAST UI Grid](https://ui.toast.com/tui-grid/)의 문서에 TOAST UI Doc 사용 전후를 비교한 것이다. 차이가 느껴지는가? JSDoc Template를 사용했을 때보다 API 정보가 잘 정리된 상태로 보인다.

* TOAST UI JSDoc Template 사용

![06-tui-grid-before](https://user-images.githubusercontent.com/4476469/67179403-255d3e80-f411-11e9-81ea-9bf73f12cbea.png)

* TOAST UI Doc 사용

![07-tui-grid-after](https://user-images.githubusercontent.com/4476469/67179405-255d3e80-f411-11e9-8427-940d1e06af73.png)

API 문서의 역할은 문서를 통해 개발자가 얻고자 하는 API 정보를 쉽게 파악할 수 있어야 한다. 단순히 폰트 크기나 색상 변경만으로는 가독성 문제를 해결하지 못한다. API 종류에 따라 어떻게 효과적으로 보여줄지 UI도 잘 고려되어 있어야 한다. TOAST UI Doc에서 몇 가지 기능들이 변경되고 추가되었다.

#### LNB 메뉴 카테고리 세분화

LNB 메뉴는 구현체 종류와 각 구현체의 멤버 종류에 따라 분류된다. TOAST UI Doc은 [7가지 메인 메뉴와 5가지 서브 메뉴](https://github.com/nhn/toast-ui.doc#api-page)로 구성되어 있다. 서브 메뉴의 카테고리를 세분화하여 LNB에서 인스턴스/스태틱 메서드, 상속 클래스 정보를 바로 확인할 수 있다.

![08-lnb](https://user-images.githubusercontent.com/4476469/67179406-255d3e80-f411-11e9-8520-214a6b1f76c1.png)

#### 파라미터 정보 노출 방식

파라미터와 프로퍼티 정보를 테이블 형태로 보여준다. 옵셔널, 기본값은 컬럼을 사용하는 대신 `[foo]`, `bar = 0`과 같이 타입 컬럼에서 구문으로 표시하여 노출 정보를 간소화했다. 또한 타입을 색상으로 구분하여 가독성을 높였다.

![09-params](https://user-images.githubusercontent.com/4476469/67179407-255d3e80-f411-11e9-8130-37ed05d4b637.png)

#### 깃헙 퍼머넌트 링크 제공

[깃헙 퍼머넌트 링크](https://help.github.com/en/articles/getting-permanent-links-to-files)는 각 API 정보 영역의 오른쪽 상단에 노출되며, JSDoc이 작성된 파일과 위치를 깃헙 리포지터리로 링크해준다. JSDoc이 작성된 API 구현 코드를 확인할 때 유용하다.

![10-permalink](https://user-images.githubusercontent.com/4476469/67179408-25f5d500-f411-11e9-860d-1ed9384ee9e8.png)

이 외에도 메뉴 하이라이팅, 아이콘으로 메서드 타입 강조 등 가독성을 위해 세부적인 요소에도 신경을 썼다. TOAST UI Doc을 사용하면 이전의 문서보다 빠르고 쉽게 API 정보를 파악할 수 있다.

### Gatsby

이번에는 개발자의 입장에서  TOAST UI Doc을 사용해야 하는 이유를 설명하려고 한다. 

앞서 설명했듯이, TOAST UI Doc은 정적 사이트 생성기로 Gatsby를 랩핑해서 사용하고 있다. Gatsby는 정적 사이트 생성기 이상의 힘을 가지고 있다. 아래 이미지는 Gatsby의 워크플로우를 보여주는데, 정적 사이트를 생성하는 과정은 다른 정적 사이트 생성기와 큰 차이가 없지만 사용된 기술 스택만큼은 그 어느 도구보다도 강력하다.

![11-gatsby](https://user-images.githubusercontent.com/4476469/67179409-25f5d500-f411-11e9-9127-d87ad08a150a.png)
(출처 : https://www.gatsbyjs.org/)

TOAST UI Doc에서 Gatsby를 사용해서 얻을 수 있었던 이점들은 다음과 같다.

#### SPA 개발

Gatsby를 사용하면 SPA(Single Page Application) 개발이 가능하다. Gatsby는 [React](https://reactjs.org/)와 [GraphQL](https://graphql.org/)을 사용하여 사이트를 SPA로 만든다. GraphQL는 데이터 소스로부터 데이터를 가져오는 역할을 하는데, Gatsby에서는 [스태틱 쿼리](https://www.gatsbyjs.org/docs/static-query/)를 제공해 페이지 코드에서 GraphQL을 쉽게 사용할 수 있다. 또한 React를 내장하고 있어 컴포넌트 개발이 가능하다. 일반적인 React 앱을 만들 때와 동일한 환경으로 개발할 수 있다.

#### 편리한 빌드 과정

[Gatsby는 CLI](https://www.gatsbyjs.org/docs/gatsby-cli/)를 제공하여 개발 및 빌드를 쉽게 할 수 있도록 도와준다. Gatsby는 Webpack을 사용해 정적 사이트를 생성하며, Webpack 설정 옵션이 내장되어 있어 사용하는 입장에서는 Gatsby 명령어만 실행하면 된다. 만약 세부 설정이 필요하다면 Gatsby에서 제공하는 설정 파일로 확장해서 사용할 수 있다. 데브 서버도 제공하여 로컬에서 실시간으로 사이트를 확인하며 개발할 수도 있다.

#### 다양한 플러그인 지원

TOAST UI Doc에서 필요한 기능을 구현하려고 할 때 [Gatsby 플러그인](https://www.gatsbyjs.org/plugins/)을 사용하여 편리하게 개발할 수 있었다. 예를 들어, 코드 하이라이팅에 필요한 설정을 직접 하는 것이 아니라 [`gatsby-remark-prismjs`](https://www.gatsbyjs.org/packages/gatsby-remark-prismjs/) 플러그인을 설치하고 코드에서 바로 사용하기만 하면 된다. Gatsby는 다양한 플러그인을 제공해 개발에 들어가는 공수를 줄여준다.

#### 정적 사이트로 배포

TOAST UI Doc에서 Gatsby를 사용할 수 있었던 가장 큰 이유이다. SPA로 개발된 사이트는 빌드되는 동안 접근할 수 있는 경로에 대해 서버 렌더링 된 페이지를 만들어낸다. 이런 과정으로 정적 사이트가 만들어지고, SPA를 지원하지 않는 깃헙 페이지에도 사용이 가능하다.
 
만약 누군가 컨트리뷰트 일환으로 TOAST UI Doc에 기능을 추가하려고 한다면, Gatsby의 도움을 받아 쉽고 재미있게 개발할 수 있을 것이다.


## TOAST UI Doc 사용 방법

TOAST UI Doc이 만들어진 배경, 장점 등을 알아보았으니 이제는 직접 사용해보자. TOAST UI Doc 사용 방법은 간단하다.

### 설치 및 환경 설정

먼저, TOAST UI Doc을 npm 글로벌로 설치한다.

``` sh
$ npm install -g @toast-ui/doc
```

다음은 문서를 생성할 프로젝트 폴더로 이동해, 루트에 환경 설정 파일(`tuidoc.config.json`)을 생성한다. 이 환경 설정 파일에 문서를 생성할 때 필요한 정보를 설정한다. 각 옵션에 대한 설명과 값 정보는 [링크](https://github.com/nhn/toast-ui.doc#setting-options-in-config-files)를 참조한다.

```
project/
  ├─ ...
  ├─ package.json
  └─ tuidoc.config.json
```

### JSDoc 작성

TOAST UI Doc이 실행되면 documentation.js는 자바스크립트 파일에서 JSDoc을 파싱하여 JSON 데이터로 가공된다. API 정보에 맞게 [JSDoc](https://jsdoc.app/index.html)을 작성한다. 아래 예제에서는 `getValue` 함수의 파라미터 및 반환값 정보가 생성될 것이다.

``` js
/**
 * Returns value of foo.
 * @param {string} foo
 * @returns {string} Title
 */
function getValue(foo) {
  return foo;
}
```

### 문서 생성

TOAST UI Doc은 문서를 편리하게 생성할 수 있도록 CLI를 제공한다. `tuidoc` 명령어를 실행하면 문서를 생성하고, `--serve` 옵션을 사용하면 생성된 문서를 로컬 서버에서 확인할 수 있다. `package.json`에 다음과 같이 스크립트를 추가한다. 정상적으로 문서 생성이 완료되었다면, 루트 아래에 `_latest`, `_[SemVer]` 2가지 이름으로 폴더가 생성된 것을 확인할 수 있다. 이렇게 생성된 폴더를 깃헙 페이지 또는 서버에 업로드하면 모든 과정이 끝난다.

```sh
npx tuidoc
```

어떤가? 정말 간단하지 않은가? 당신의 첫 번째 TOAST UI Doc 문서가 만들어졌다!

## 맺음말

TOAST UI Doc은 1년이라는 시간에 걸쳐 장기간으로 진행된 프로젝트였다. Gatsby v1.0으로 시작해 개발을 진행하다 메이저 버전으로 업데이트 하면서 난항을 겪기도 했었고, 개발 완료 시점에는 TOAST UI의 전 제품에 적용하면서 누락된 부분들은 없는지 체크하는 과정이 출시일을 더디게 만들었다. 늘 그렇듯이 어려움은 있고 고비도 찾아온다. 그럼에도 불구하고 TOAST UI Doc을 개발하며 거쳐온 모든 과정은 *문서화 도구의 A부터 Z를 알게 만들어 준 아주 값진 경험* 이 되었다. TOAST UI Doc으로 TOAST UI 문서를 안녕하게 만들었으니, 이제 당신이 만든 자바스크립트 라이브러리의 API 문서도 안녕하게 만들어보길 바란다. 💪

다운로드는 [여기](https://github.com/nhn/toast-ui.doc)에서 할 수 있다.