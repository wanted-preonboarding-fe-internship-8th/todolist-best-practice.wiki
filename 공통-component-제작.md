# 공통 Component

## 0. Directory
`src/components/common/`

## 1. 선정 이유
- Best Practice: 슬기 님
- 여러 page에서 공통적으로 사용되는 component인 `Button`, `Input`, `Modal`을 제작해 재사용성을 높였습니다.
- `width`, `height` 등의 style 속성과 `onClick` 이벤트 등을 `props`로 넘겨 사용할 수 있어 코드가 간결하고 사용이 효율적입니다.
- 다음 프로젝트에서도 사용할 수 있도록 design style guide 역할을 합니다.

## 2. Code

### Button

`src/components/common/Button/index.js`

```
const StyledButton = styled.button`
  width: ${(props) => props.width};
  height: ${(props) => props.height};
  margin: ${(props) => props.margin};
  border-radius: 10px;
  background: ${(props) => props.background};
  outline: none;
  color: ${(props) => props.color};
  font-size: 16px;
  font-weight: 500;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;

  & .disabled {
    width: 100%;
    height: 100%;
    border-radius: 10px;
    cursor: auto;
    color: var(--gray6);
    background-color: var(--gray3);
    display: flex;
    align-items: center;
    justify-content: center;
  }
`;

export default function Button({
  text,
  className = '',
  width = '282px',
  height = '45px',
  margin = '10px 0 0 0',
  background = 'var(--gradient-blue)',
  color = 'var(--white)',
  disabled = false,
  onClick,
}) {
  return (
    <StyledButton
      className={className}
      onClick={onClick}
      disabled={disabled}
      width={width}
      height={height}
      margin={margin}
      background={background}
      color={color}
    >
      <div className={disabled ? 'disabled' : null}>{text}</div>
    </StyledButton>
  );
}
```

### Input

`src/components/common/Input/index.js`

```
const StyledInput = styled.div`
  width: ${(props) => props.width};

  & .input {
    width: ${(props) => props.width};
    height: 45px;
    padding: ${(props) => props.padding};
    margin-bottom: 10px;
    background-color: var(--white);
    font-size: 16px;
    border: 1px solid var(--gray5);
    border-radius: ${(props) => props.borderRadius};

    outline: ${(props) => props.outline};
    box-sizing: ${(props) => props.boxSizing};

    ::placeholder {
      color: var(--gray6);
    }
    &:focus {
      outline: none;
    }
  }
  & .warning {
    display: flex;
    align-items: center;
    justify-content: center;
    margin-bottom: 10px;
    line-height: 1.2;
    color: var(--error);
    font-size: 1em;
    p {
      font-size: 14px;
    }
  }
`;

export default function Input({
  className,
  value,
  type,
  width = '280px',
  padding = '0 0 0 4px',
  borderRadius = '6px',
  outline,
  boxSizing,
  placeholder = '',
  warningText,
  disabled,
  name,
  onClick,
  onChange,
  onKeyPress,
}) {
  return (
    <StyledInput
      warningText={warningText}
      className={`${className}`}
      width={width}
      padding={padding}
      borderRadius={borderRadius}
      outline={outline}
      boxSizing={boxSizing}
    >
      <input
        disabled={disabled}
        placeholder={placeholder}
        type={type}
        className="input"
        value={value}
        onChange={onChange}
        onKeyPress={onKeyPress}
        onClick={onClick}
        name={name}
      />
      {warningText && (
        <div className="warning">
          <p>{warningText} </p>
        </div>
      )}
    </StyledInput>
  );
}
```

### Modal

`src/components/common/Modal/index.js`

```
const StyledModal = styled.div`
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  position: fixed;
  top: 50%;
  left: 50%;
  width: 350px;
  height: 170px;
  transform: translate(-50%, -50%);
  border: 1px solid var(--gray5);
  border-radius: 20px;
  background-color: var(--white);
  color: var(--black);
  text-align: center;
  z-index: 10;
  & .modal-text {
    font-size: 16px;
    margin-bottom: 20px;
  }
  & .close {
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 15px;
    font-size: 16px;
    width: 70px;
    height: 30px;
    background-color: var(--gray3);
    color: var(--black);
    cursor: pointer;
    &:hover {
      background: var(--gradient-blue);
      color: var(--white);
    }
  }
`;

export const Overlay = styled.div`
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background: rgba(0, 0, 0, 0.8);
  z-index: 9;
`;

export default function Modal({ text, close, onClose }) {
  return (
    <>
      <StyledModal>
        <div className="modal-text">{text}</div>
        <div onClick={onClose} className="close">
          {close}
        </div>
      </StyledModal>
      <Overlay className="cursor-pointer" onClick={onClose} />
    </>
  );
}
```

