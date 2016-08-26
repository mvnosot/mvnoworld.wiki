Welcome to the mvnoworld wiki!


----------------------------------------------------------------------------
[express]

1. node.js 프로젝트 생성

$rm -rf *

$mkdir mvnosot_app

$cd mvnosot_app

$npm init

$npm install -g express-generator

$express -f .

$npm install;


=> 참고

bin: www.js (express서버 실행 js)

public: Static resource

routes: view와 연결할 js(MVC패턴의 Controller)

views: view(최초생성 .jade)

app.js: 서버와 routes연결 및 서버셋팅 미들웨어

package.json: 서버 npm module관리


2. package.json에 dependencies 추가

"ejs":"*"

$npm install;

3. app.js 코드변경

app.set('view engine', 'ejs');

views/index.ejs 파일생성

<html>

<head>

<title></title>

</head>

<body><%=title%></body>

</html>

4. express서버실행(www.js)

실행된 호스트명으로 접속


----------------------------------------------------------------------------
[nodemon]
$npm install -g nodemon

$nodemon -v

$nodemon

그냥 node app.js를 입력해도 실행은 됩니다만, nodemon을 사용하면 두가지 장점이 있습니다. 
첫번째로 nodemon은 package.json에서 실행할 js파일을 읽어오기 때문에 js파일을 따로 입력하지 않아도 됩니다. 
별로 크게 도움이 되지는 않지만 두번째 장점이 굉장히 큽니다. nodemon은 js파일이 변경될때마다 이를 감지하고 서버를 재시작시킵니다. 
개발하는 동안 코드를 변경하게 되면 자동으로 변경 내용이 적용되므로 편리합니다. 
node app.js를 사용하는 경우 내용 변경이 있을때마다 ctrl + c를 눌러 서버를 끄고 다시 node app.js를 입력하여 서버를 다시 켜야합니다.

----------------------------------------------------------------------------
[mongo db]

1. mongodb 클라우드서비스 신청

https://mlab.com

개발 공용 DB : ljw_mvno / mvno1234

+To connect using the mongo shell:

mongo ds011963.mlab.com:11963/testmg -u <dbuser> -p <dbpassword>

+To connect using a driver via the standard MongoDB URI (what's this?):

mongodb://<dbuser>:<dbpassword>@ds011963.mlab.com:11963/testmg

mongodb://scott:tiger@ds011963.mlab.com:11963/testmg


2. mongodb c9로컬에서 실행하는 경우

1)설치 : sudo apt-get install -y mongodb-org

1)실행sh 생성

$ mkdir data

$ echo 'mongod --bind_ip=$IP --dbpath=data --nojournal --rest "$@"' > mongod

$ chmod a+x mongod

2) db실행

$ ./mongod

3) db접속확인

$ mongo

4) admin계정 사용 

$ use admin 
 
5) 스크립스 실행  

$ load ("custs.sql") 

$ load ("numrscs.sql") 

$ load ("prods.sql") 

$ load ("users.sql") 
  
6) DB 재기동 시 아래 오류 발생 대처법 

"Unclean shutdown detected."

mongod.exe –repair

7) free space 오류 해결법
2016-08-26T06:54:29.188+0000 [initandlisten] ERROR: Insufficient free space for journal files
2016-08-26T06:54:29.188+0000 [initandlisten] Please make at least 3379MB available in /data/db/journal or use --smallfiles

mongod --dbpath node_modules/mongodb/data --repair --repairpath node_modules/mongodb/data/journal

[mongodb] 사용

help [option]: 문법에 대한 도움말을 보여준다. option 인수로 도움말이 필요한 특정 영역을 지정할 수 있다. 
 
use [database] : 현재 데이터베이스 핸들을 변경한다. 데이터베이스 작업은 현재 데이터베이스 핸들에서 처리된다.  

show [option] : option 인수에 따라 목록을 보여준다. option의 값으로 다음 값들이 있다.  

1. dbs : 데이터베이스의 목록을 출력한다.  

2. conllections : 현재 데이터베이스 컬렉션의 목록을 출력한다.  

3. profile : 1밀리초 이상 걸린 가장 최근의 **system.profile` 항목들을 출력한다.  

4. log [name] : 로그인한 내역을 출력한다. name의 디폴트는 global 이다.  

5. exit : 데이터베이스를 종료한다.  

  
db.collection.insert(  

   <document or array of documents>,  

   {  

     writeConcern: <document>,  

     ordered: <boolean>  

   }  

)  

db.collection.find() 
 
db.collection.drop() 
 
  
[몽고DB 셸 메소드 이해]  

다음은 셸 메소드의 몇가지 예이다.  
  
load(script): 셸 내부의 자바스크립트 파일을 로드하고 실행한다. -> load("/tmp/db_update.js")  

UUID(string): 32-바이트 16진수 문자열을 BSON UUID로 변환한다.  

db.auth(username, password): 현재 데이터베이스에 대해 접속 가능 여부를 확인한다.  

네이티브 메소드 전체 목록은 다음 URL에서 확인한다.(http://docs.mongodb.org/manual/reference/method/#native)  

  
----------------------------------------------------------------------------
[mongoose] : MongoDB 연동 라이브러리

1. mongoose 설치

$ npm install mongoose

2. conn생성

var mongoose    = require('mongoose');

mongoose.connect("mongodb://....");

var db = mongoose.connection;

db.once("open",function(){

    console.log("DB connected!");

});

db.on("error",function(err){

    console.log("DB error : " + err)

});

3. app.js에 CRUD작성

http://blog.naver.com/azure0777/220488363644

- 참고 : mongoosejs.com/docs/api.html - 

findOne : 하나의 데이터 조회(1개일때만 사용)

find : 모든 데이터 조회

create : shceme과 일치하는 데이터 생성

findOneAndUpate : 데이터를 찾아 교체

findOneAndRemove : 데이터 삭제

----------------------------------------------------------------------------
[RESTful]

http://blog.naver.com/azure0777/220488363644

----------------------------------------------------------------------------
[게시판 API]

http://blog.naver.com/azure0777/220516966110

=> github.com/imtaekh/my_app/tree/9eefb7446bf8e7d665397c34faafb39a822fc344


1. body-parser설치

$npm install --save body-parser

2. REST Client 설치(REST API 테스트하기 위한 프로그램)

Insomnia : chrome.google.com/webstore

3. model 생성

mongoose.Schema();

mongoose.mode();

스키마옵션참고=> mongoosejs.com/docs/api.html#schematype_SchemaType-default

4. route 생성

-참고-

1. API 만 만들땐(이를 back end 개발이라고 합니다) new, edit route이 필요 없고,

2. back end 개발자가 API를 따로 개발하거나 이미 만들어진 API를 사용하는 경우(이를 front end 개발이라고 합니다.) create, update, destroy route은 필요하지 않습니다.

3. 참고로 혼자서 front end와 back end를 동시에 개발하는 것을 full stack이라고 합니다.


find, findById, findByIdAndUpdate, findByIdAndRemove.. 

참고=> mongoosejs.com/docs/api.html#model_Model.find


----------------------------------------------------------------------------
[게시판 API](EJC, method-override, front end 개발)

http://blog.naver.com/azure0777/220517947597

=> github.com/imtaekh/my_app/tree/e814009432ea23bf512071ff4a4927849c7baa8d

※나중에: express-ejs-layouts package


1. partial 만들기

2. index view 만들기

3. delete 버튼

form을 써서 Delete 신호를 보내야 하는데 대부분 브라우저가 post를 제외한 나머지 신호를 차단하므로 우회하기 위한 package 설치

$npm install --save method-override 

----------------------------------------------------------------------------
[git hub]

git config --global user.name "[github name]"

git config --global user.email "[github email]"

git init

git remote add origin git@github.com:[github url]

--git remote rm origin

git remote -v

--commit

git add .

git commit -m "First commit"

--pull

git pull [origin master]

--push

git push -u origin master

git push


----------------------------------------------------------------------------
pingendo (Online HTML EDITOR)

1. 사용법(동영상) - https://www.youtube.com/watch?v=GNhwoh429ik

----------------------------------------------------------------------------
Bootstrap 

1. 매뉴얼 - http://bootstrapk.com

2. Tutorial - http://www.w3schools.com/bootstrap

3. Theme - http://bootswatch.com


