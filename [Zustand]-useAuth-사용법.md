### 이 코드가 하는 일
이 코드는 로그인 상태를 전역에서 관리하기 위한 Zustand 스토어입니다.
로그인한 사용자 정보를 저장하고 로그인 및 로그아웃 기능을 제공합니다.
그리고 브라우저를 새로고침해도 로그인 상태가 유지되도록 localStorage에 자동으로 저장 됩니다.


***

## 구성 설명
![interface](https://github.com/user-attachments/assets/1f568b14-debb-403a-823b-21b3ffa0fccc)

* userData: 현재 로그인한 사용자 정보입니다. (없으면 null);
* login: 로그인 시 사용자 정보를 받아 상태로 저장합니다.
* logout: 로그아웃 시 상태를 초기화(null)합니다.

### Zustand + persist 미들웨어
![useAuth](https://github.com/user-attachments/assets/45ffe60d-1793-4d57-b207-1fcea88ea933)

* persist: Zustand 상태를 localStorage에 저장합니다.
* createJSONStorage: JSON 형태로 localStorage에 저장됩니다.
* 'auth-data': localStorage에 저장될 키 이름입니다.


***

## 사용 방법
1. userData
userData는 useAuth를 import해와서 다음과 같이 구조 분해 할당을 이용해 사용하시면 됩니다. <br>
`const { userData } = useAuth();` <br>
userData는 로그인이 되면 리스폰스 데이터를 저장할 수 있도록 해놓았기 때문에 필요하신 데이터를 여기서 뽑아 사용하시면 됩니다. (참고: 저는 useState를 사용할 때 state값과 비슷한 용도라고 이해했습니다.)

2. login
login은 login 할 때 POST 리퀘스트 보내는 함수 안에 login(response.data)를 넣어주시면 됩니다.<br>(약간 setState 느낌으로 사용하시면 될 것 같습니다.)

3. logout
logout은 별도의 값을 넣어줄 필요없이 logout 리퀘스트를 보내는 함수 안에 logout()을 넣어주시면 됩니다. 내부적으로 userData를 null로 바꾸도록 설정했기 때문에 별도의 처리 없이 사용하시면 됩니다.

