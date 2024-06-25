Node.js에는 CommonJS 모듈과 ECMAScript 모듈, 두 가지 모듈 시스템이 있습니다.

내용을 자세히 알아보기에 앞서 아래 글을 읽고 오시는 걸 추천 드립니다. <br />
[CommonJS와 ESM에 모두 대응하는 라이브러리 개발하기: exports field](https://toss.tech/article/commonjs-esm-exports-field)

### CommonJS 
[Modules: CommonJS modules](https://nodejs.org/api/modules.html)

Node.js는 다음 사항들을 CommonJS 모듈로 처리합니다.
- .cjs 확장자를 가진 파일
- 가장 가까운 상위 package.json 파일에 type 값이 commonjs인 경우 .js 확장자를 가진 파일
- package.json 파일에 type 설정이 없고, 상위 디렉토리에도 해당 설정이 없는 경우 파일의 내용에 따라 CommonJS 모듈인지 판단 (구문 오류가 없고, ESM으로 해석될 수 있는 코드가 없는 경우)
- .mjs, .cjs, .json, .node, .js 확장자가 아닌 다른 확장자를 가진 파일들 중 가장 가까운 상위 디렉토리에 있는 package.json 파일에 type 값이 module로 설정되어 있는 경우, 해당 파일이 require() 함수를 통해 불러와지는 경우 (다만, cli entry point로 사용되는 경우에는 ECMAScript로 인식)

require() 호출은 항상 CommonJS 모듈 로더를 사용하고 import() 호출은 항상 ESM 모듈 로더를 사용합니다.

require() 호출 시 Node.js가 모듈을 불러오는 불러오는 방법은 다음과 같습니다.
경로 Y에 있는 모듈의 require(X)
- X가 Node.js의 코어 모듈인지 확인합니다. 코어 모듈은 Node.js 설치 시 함께 제공되는 모듈들을 의미합니다.
- X가 /로 시작하는 경우 파일 시스템의 루트부터 경로를 해석합니다.
- X가 ./또는 ../로 시작하면 상대 경로를 해석합니다.
- X가 #으로 시작하는 경우, 패키지의 package.json 파일을 검사한 후 모듈을 로드합니다.
    - `const packageModule = require('#lib/utils');`
    이때, '#lib/utils'는 현재 모듈이 위치한 디렉토리의 부모 디렉토리의 package.json 파일에서 "exports" 필드를 참조하여 lib/utils 모듈을 로드합니다.
- X가 패키지의 자기 참조인 경우, 패키지 내부 자원을 로드합니다.
    - `const internalModule = require('./internal-module');`
    이때, './internal-module'는 현재 패키지 내의 internal-module 모듈을 로드합니다.
- X가 node_modules에 있는 외부 패키지인 경우 node_modules 디렉터리에서 패키지를 검색하여 로드합니다.
    - `const externalModule = require('lodash');`
    이때, 'lodash'는 node_modules 디렉토리에서 lodash 패키지를 검색하여 해당 패키지의 모듈을 로드합니다.
이 과정에서 모듈을 찾을 수 없다면 에러를 발생시킵니다.

Node.js 코어 모듈은 일반적으로 lib/ 폴더에 위치해 있습니다.
코어 모듈은 이 lib/ 폴더에서 가져오게 됩니다.

Node.js에서 파일 모듈을 가져올 때, 정확한 파일명을 찾지 못하면, .js, .json, .node 확장자를 붙여 검색을 시도합니다.
만약, 로드하는 과정에서 다른 확장자를 가진 것을 발견할 시 확장자를 포함한 이름을 require() 함수에 넘겨주게 됩니다.
확장자를 명시하게 되면 파일 탐색 과정에서 추가적인 검색 단계를 생략할 수 있어 약간의 속도 향상을 가져올 수 있습니다.

Node.js에서 외부 패키지를 가져오는 과정에 대해 조금 더 알아봅시다.
이 과정은 위 경로 결정 알고리즘에 따라 동작합니다.
require('bar.js')를 호출했을 때 내장 모듈이 아니고, 절대/상대 경로가 아니라면 현재 모듈의 디렉토리에서 시작해 모듈을 검색합니다.
`/home/ry/projects/foo.js`에서 require('bar.js') 호출 시 다음 위치들을 순차적으로 검색하며 bar.js를 찾습니다.
- `/home/ry/projects/node_modules/bar.js`
- `/home/ry/node_modules/bar.js`
- `/home/node_modules/bar.js`
- `/node_modules/bar.js`

그리고 외부 패키지를 가져올 때 하위 모듈을 가져올 수도 있습니다.
예를 들어, require('example-module/path/to/file')는 example-module 패키지 내의 path/to/file 모듈을 요구합니다.