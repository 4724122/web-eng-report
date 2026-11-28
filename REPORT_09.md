# 第9回　Webエンジニアリング演習　レポート
## 学籍番号
 (4724122)
## Stateの一覧と役割
 (コード　→
 const [todos, setTodos] = useState<Todo[](initialTodos);
  const [title, setTitle] = useState<string>("");

  titleの保持するデータ型はstring型、初期値は””と定義されている。またユーザーの入力に合わせてsetTitle()が実行されることでtitleに最新の文字列が保持される。handleSubmitで新しいTODOを作成する際、titleの中に保持されている文字列を新しいTODOのタイトルとして利用されている。したがってtitleの役割は入力された文字列をリアルタイムに保持することと、新しいTODOのタイトル生成に使われることである。
  todosの保持するデータ型はTodo[]型(配列)、初期値はinitialTodosと定義されている。またTodo[]配列の中にはidとtitle、completedを保持している。新規TODOの追加時や完了状態の切り替え時にtodosのデータも更新される。その後todosに保持されているデータはTodoListコンポーネントに渡され画面一覧の描画に利用されている。したがってtodosの役割はTodo[]型のデータを保持することと、TODOの一覧を表示するコンポーネントであるTodoListの引数として利用されることである。)
## 完了ボタンから画面更新まで
 (Stateの持ち主はAppという親コンポーネントで、Stateであるtodosは子コンポーネントに渡す際のPropsとして利用される。TodoItemに記述されているonClick={() => onToggle(todo.id)}というコードにより完了ボタンをクリックされた時、親コンポーネント(App)内にあるtoggleTodoを実行するためにonToggle()関数を呼び出す。またこの際どのTODOが押されたかを親に伝えるためにtodo.idを引数として渡す。これにより親コンポーネントにあるtoggleTodo(id)が実行される。toggleTodoではsetTodosが呼ばれ、completedだけを反転させた新しい配列を生成し、todosというStateが更新される。Stateの更新を検知したReactによって再レンダリングされると、todosがPropsとしてまた子コンポーネントに渡され、画面の表示が変わる)
## 空白入力を防ぐコードと確認結果
 ( event.preventDefault();の下に以下のコードを入力した。
 コード　→
    const normalizedTitle: string = title.trim();
    if (normalizedTitle === "") {
      return;
    }

確認結果　→　
空文字のまま追加ボタンを押しても一覧の件数が変わらなかった。また3つの空白を入れて追加ボタンを押しても一覧の件数が変わらなかった。「レポートを書く」この文字列の前後に空白を入力して追加ボタンを押したが、前後の空白が消され「レポートを書く」という文字列のみが一覧に追加・表示された。空白も入れず文字列のみを入力し追加ボタンを押すとTODOの一覧に追加・表示された。文字列を書かないとEnterを押しても追加されないが、前後空白・通常入力ではEnterを押したら一覧に追加されたことに加え、完了状態を変更するボタンもしっかり表示された。
)