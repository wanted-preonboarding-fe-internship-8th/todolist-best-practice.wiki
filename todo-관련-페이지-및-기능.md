## 1. Best Practice

- 제작된 개별 Todo Component를 이용해 Todo Page 내부에서만 기능을 제작 후, props를 전달하여 완성하는 방식으로 선택하였습니다. 또한, 공통 Component Input, Button 등을 사용하였습니다.
    
    ```jsx
    <ul className="todo-list">
      {todos?.map((todo) => {
        return (
          <TodoItem
            key={todo.id}
            todo={todo}
            isEditing={isEditTodoId === todo.id}
            editValue={todoInputValue.update}
            onChangeEditStatus={() => onChangeEditStatus(todo.id, todo.todo)}
            onChangeEditValue={(e) =>
              setTodoInputValue({ ...todoInputValue, update: e.target.value })
            }
            onUpdateTodo={onUpdateTodo}
            onDeleteTodo={() => onDeleteTodo(todo.id)}
          />
        );
      })}
    </ul>
    ```
    
    ```jsx
    <Input
      name="todo"
      type="text"
      width="450px"
      value={todoInputValue.post}
      onChange={(e) =>
        setTodoInputValue({ ...todoInputValue, post: e.target.value })
      }
      onKeyPress={(e) =>
        e.key === 'Enter' && onCreateTodo(todoInputValue.post)
      }
      placeholder="항목을 추가하세요"
    />
    <Button
      onClick={() => onCreateTodo(todoInputValue.post)}
      width="45px"
      height="45px"
      margin="0 0 0 10px"
      background=""
      color="var(--primary-400)"
      text="추가"
    />
    ```
    
- 예외처리의 경우, isModalOpen 상태를 관리하여, [isModalOpen.open](http://isModalOpen.open)이 true인 경우, 화면에 render 되도록 구현하였습니다.
    
    ```jsx
    const [isModalOpen, setIsModalOpen] = useState({ open: false, message: "" });
    
    /**
     * modal open
     * @param {string} message error text
     */
    const onModalOpen = (message) => {
      setIsModalOpen({
        open: true,
        message: message,
      });
    };
    
    //jsx 내부
    {
      isModalOpen.open && (
        <Modal
          text={isModalOpen.message}
          close="확인"
          onClose={() => setIsModalOpen({ ...isModalOpen, open: false })}
        />
      )
    }
    ```
    
- api/todo에서 정리한 axios 함수를 import 하여 crud 각각을 함수로 구현하였습니다. 또한, 앞서 구현한 modal을 이용하여 예외처리를 하였습니다.
    
    ```jsx
    /**
     * get todos
     */
    const onGetTodos = useCallback(async () => {
      await getTodos()
        .then((response) => {
          setTodos(response);
        })
        .catch((error) => {
          onModalOpen(error.response.data.message);
        });
    }, []);
    
    /**
     * create todo
     * @param {string} value todo text
     */
    const onCreateTodo = async (value) => {
      await createTodo(value)
        .then(() => {
          onGetTodos();
          setTodoInputValue({ ...todoInputValue, post: "" });
        })
        .catch((error) => {
          onModalOpen(error.response.data.message);
        });
    };
    
    /**
     * delete todo
     * @param {number} id todo id
     */
    const onDeleteTodo = async (id) => {
      await deleteTodo(id)
        .then(() => {
          onGetTodos();
        })
        .catch((error) => {
          onModalOpen(error.response.data.message);
        });
    };
    
    /**
     * update todo
     * @param {number} id todo id
     * @param {string} todo todo text
     * @param {boolean} isCompleted todo complete state
     */
    const onUpdateTodo = async (id, todo, isCompleted) => {
      await updateTodo(id, todo, isCompleted)
        .then(() => {
          setIsEditTodoId(undefined);
          onGetTodos();
        })
        .catch((error) => {
          onModalOpen(error.response.data.message);
        });
    };
    
    /**
     * edit todo
     * @param {number} id todo id
     * @param {string} todo todo text
     */
    const onChangeEditStatus = (id, todo) => {
      setIsEditTodoId(id);
      setTodoInputValue({ ...todoInputValue, update: todo });
    };
    
    useEffect(() => {
      onGetTodos();
    }, [onGetTodos]);
    ```
    
- localStorage의 token 값을 삭제하고, navigate로 로그인 페이지로 이동하는 logout 기능을 구현하였습니다.
    
    ```jsx
    //logout
    const logout = () => {
      if (!localStorage.getItem("token")) return;
      localStorage.removeItem("token");
      navigate("/");
    };
    
    //jsx 내부
    <Button
      onClick={() => logout()}
      width="100px"
      height="45px"
      margin="0 0 0 10px"
      background="none"
      color="var(--gray6)"
      text="로그아웃"
    />
    ```
    

## 2. 선정 이유

공통 컴포넌트를 사용하여, 코드 구현의 능률을 높일 수 있었고, todoItem 컴포넌트를 통해, 해당 todo에 필요한 기능을 좀 더 직관적으로 정리할 수 있었습니다. 특히, 함수 하나가 너무 많은 기능을 하지 않도록 구현하였고, Modal component를 사용하여 예외처리를 할 수 있었습니다.