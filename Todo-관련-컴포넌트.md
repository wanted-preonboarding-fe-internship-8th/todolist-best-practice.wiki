# todo 관련 컴포넌트

## Best Practice

`components` 디렉토리 아래에 공통 컴포넌트 외에 도메인별로 사용하는 컴포넌트를 모아놓는 방향을 선택하였습니다.

```jsx
├──	src
│	├── Api
│	│   └── auth
│	│   └── todo
│	│   └── axios
│	│
│	├── Components
│	│   └── Common
│	│        └── Input
│	│        └── Button
│	│        └── Modal
│	│   └── Todo
│	│        └── TodoItem
```

```jsx
export default function TodoItem({
  todo,
  isEditing,
  editValue,
  onChangeEditValue,
  onChangeEditStatus,
  onUpdateTodo,
  onDeleteTodo,
}) {
  const IconStyleSmall = { width: 20, height: 20, cursor: 'pointer' };
  const IconStyle = { width: 23, height: 23, cursor: 'pointer' };

  return (
    <Wrapper>
      {todo.isCompleted ? (
        <RiCheckboxCircleFill
          style={IconStyle}
          onClick={() => onUpdateTodo(todo.id, todo.todo, false)}
        />
      ) : (
        <RiCheckboxBlankCircleFill
          style={IconStyle}
          onClick={() => onUpdateTodo(todo.id, todo.todo, true)}
        />
      )}
      {isEditing ? (
        <>
          <Input
            name="todo"
            type="text"
            width="400px"
            padding="4px 6px"
            borderRadius="2px"
            boxSizing="border-box"
            outline="none"
            placeholder="항목을 추가하세요"
            onChange={(e) => onChangeEditValue(e)}
            value={editValue}
          />
          <AiOutlineCheck
            style={IconStyleSmall}
            onClick={() => onUpdateTodo(todo.id, editValue, todo.isCompleted)}
          />
        </>
      ) : (
        <>
          <Text isCompleted={todo.isCompleted}>{todo.todo}</Text>
          <FiEdit style={IconStyleSmall} onClick={() => onChangeEditStatus()} />
        </>
      )}
      <BsTrash
        style={IconStyleSmall}
        onClick={() => {
          onDeleteTodo();
        }}
      />
    </Wrapper>
  );
}
```

- 재사용 가능성이 있는 컴포넌트에서는 props를 받아 스타일을 용도에 맞게 수정할 수 있도록 하였습니다.
- 함수 로직들을 해당 컴포넌트를 사용하는 페이지에서 props로 내려주어 사용하도록 하였습니다.

## 선정 이유

재사용성에 초점을 맞춰 컴포넌트를 구분하였습니다. 또한 다른 페이지에서도 사용하고 있는 컴포넌트들을 공통 컴포넌트로 분리하여 props를 넘겨주며 재사용하였습니다. 컴포넌트를 사용하는 도메인별로 구분함으로써 협업에 있어서 이점이 있고, 불필요한 중복 코드를 작성할 필요가 없어져서 개발 리소스가 결과적으로 줄어들게 됩니다.