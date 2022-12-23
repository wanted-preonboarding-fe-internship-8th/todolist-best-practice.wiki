## **1. 폴더 구조**

### **Best Practice - 이슬기 님**

폴더구조를 크게 Api, Components, Pages, Utils 폴더로 구성하였습니다.

- component 단은 오로지 props를 넘겨 받아 render 를 위해 사용하는 식으로, 내부에서 재사용 되지 않는 함수나 변수를 최대한 작성하지 않도록 하였습니다.
- page단에서 기능을 작성하도록 하였습니다.
- Utils 폴더에서는 validation 함수 같은 필요한 기능들을 작성하도록 하였습니다.

---

```
src
 ┣ api
 ┃ ┣ auth
 ┃ ┃ ┗ index.js
 ┃ ┣ axios
 ┃ ┃ ┗ index.js
 ┃ ┗ todo
 ┃ ┃ ┗ index.js
 ┣ assets
 ┃ ┗ styles
 ┃ ┃ ┗ global.js
 ┣ components
 ┃ ┣ common
 ┃ ┃ ┣ Button
 ┃ ┃ ┃ ┗ index.js
 ┃ ┃ ┣ Input
 ┃ ┃ ┃ ┗ index.js
 ┃ ┃ ┗ Modal
 ┃ ┃ ┃ ┗ index.js
 ┃ ┗ todo
 ┃ ┃ ┗ TodoItem.jsx
 ┣ pages
 ┃ ┣ Auth
 ┃ ┃ ┣ Login
 ┃ ┃ ┃ ┣ index.js
 ┃ ┃ ┃ ┗ style.js
 ┃ ┃ ┗ SignUp
 ┃ ┃ ┃ ┣ index.js
 ┃ ┃ ┃ ┗ style.js
 ┃ ┗ Todo
 ┃ ┃ ┣ index.js
 ┃ ┃ ┗ style.js
 ┣ utils
 ┃ ┗ validations.js
 ┣ index.js
 ┣ Root.js
 ┗ router.js
```

## **2. router 설정**

### **Best Practice - 신원재 님**

- react Router v6의 신기능으로 나온 RouterProvider와 createBrowserRouter를 이용하여 Routes 구조를 따로 분리하는 방향으로 진행하였습니다.

### **index.js**

```jsx
const root = ReactDOM.createRoot(document.getElementById('root'))
root.render(
  <React.StrictMode>
    <RouterProvider router={router} />
  </React.StrictMode>
);
```

### router.js

```jsx
const router = createBrowserRouter([
  {
    path: '/',
    element: <Root />,
    children: [
      {
        path: '',
        element: <Login />,
      },
      {
        path: 'todo',
        element: <Todo />,
      },
    ],
  },
  {
    path: 'signup',
    element: <SignUp />,
  },
]);
```

---

## **3. api**

### **Best Practice - 이슬기 님**

- axios interceptor를 사용하여 요청과 응답의 전처리를 함으로써 header Authorization 관리를 한번에 처리하였습니다.
- baseURL을 설정하여, 서버주소가 변하는 일이 있더라도 환경변수만 바꾸면 되도록 설정하였습니다.

```jsx
import axios from 'axios';

const instance = axios.create({
  baseURL: process.env.REACT_APP_SERVER_URL,
  headers: {
    accept: 'application/json',
    'Content-Type': 'application/json',
  },
});

instance.interceptors.request.use(
  (config) => {
    const accesstoken = window.localStorage.getItem('token');
    if (!config.headers.Authorization) {
      config.headers.Authorization = `Bearer ${accesstoken}`;
    }
    return config;
  },
  (error) => {
    return Promise.reject(error);
  },
);

axios.interceptors.response.use(
  (response) => {
    return response;
  },
  async (error) => {
    if (error.message === 'Network Error' || error.response.status === 401) {
      if (!localStorage.getItem('token')) {
        window.location.href = '/';
        return false;
      }
      localStorage.removeItem('token');
      window.location.href = '/';
      return Promise.reject(error);
    }
    return Promise.reject(error);
  },
);

export default instance;
```

---

## **4. validation**

### **Best Practice - 신원재 님**

- validation 관련 기능을 Utils 폴더의 validation.js 파일안에 따로 구조화하여 사용하였습니다.
```jsx
export const emailValidation = (email) => {
  const emailReg = /^[a-zA-Z\d._-]+@[a-zA-Z\d.-]+\.[a-zA-Z]{2,4}$/;
  return emailReg.test(email);
};

export const passwordValidation = (password) => password.length >= 8;
```

---