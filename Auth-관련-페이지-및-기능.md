## 1. 로그인/회원가입 페이지

### 벨리데이션 에러메세지

**Best Practice - 이슬기 님**

**선정 이유**

에러메세지를 커스텀 Input 안에서 props로 넘겨 보여줘서 별도로 에러메세지를 위한 코드를 작성하지 않아도 되서 선정했습니다.
또한 커스텀 Input을 재사용할 수 있게 제작하여 다른 곳에도 사용할 수 있어서 효율적이라고 생각했습니다.

Input.ts
```js
export default function Input({
  className,
  value,
  type,
  placeholder = "",
  warningText,
  disabled,
  name,
  onClick,
  onChange,
}: InputProps) {
  return (
    <StyledInput warningText={warningText} className={`${className}`}>
      <input
        disabled={disabled}
        placeholder={placeholder}
        type={type}
        className="input"
        value={value}
        onChange={onChange}
        onClick={onClick}
        name={name}
      />
      {warningText && <div className="warning">{warningText}</div>}
    </StyledInput>
  );
}
````

Login.jsx
```js
<Input
  name="email"
  type="email"
  value={email}
  onChange={onChangeEmail}
  className="user-input"
  placeholder="아이디를 입력해주세요"
  warningText={email ? "이메일 형식이 아닙니다.": null}
/>
````
---
### 예외처리

**Best Practice - 이슬기 님**

** 선정 이유**

try catch문을 이용하여 에러를 커스텀 modal을 이용하여 화면에 보여줘서 좋았습니다. 
또한 커스텀 modal을 재사용할 수 있게 제작하여 해당 로그인/회원가입 예외처리 뿐만이 아니라 다른 곳에도 사용할 수 있어서 효율적이라고 생각했습니다.

```js
//0. modal
const [isModalOpen, setIsModalOpen] = useState({
  open: false,
  message: "",
});

await signIn(auth.email, auth.password)
  .then((response) => {
    const data: any = response;
    if (data) {
      localStorage.setItem("token", data["access_token"]);
      navigate("/todo");
    }
  })
  .catch((error) => {
    //1. error 시 message를 modalOpen state에 담는다.
    setIsModalOpen({
      open: true,
      message: error.response.data.message,
    });
  });

//2. modalOpen.open 시 render한다.
{
  isModalOpen.open && (
    <Modal
      text={isModalOpen.message}
      close="확인"
      onClose={() => setIsModalOpen({ ...isModalOpen, open: false })}
    />
  );
}
```
---

### 로그인 여부에 따른 리다이렉트 처리

**Best Practice - 이슬기 님**

** 선정 이유**

각 페이지 마다 useEffect를 선언하여 중복된 코드를 작성하는 것보다, 최상단 root.js에 선언함으로써 리다이렉트 처리를 간결하게 작성하여서 선정했습니다.

```js
useEffect(() => {
  if (localStorage.getItem("token")) {
    navigate("/todo");
  } else {
    navigate("/");
  }
}, [navigate]);

```