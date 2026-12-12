# 第11回　Webエンジニアリング演習　レポート
## 学籍番号
(4724122)
## ServerとClientの分担図
(app/todos/page.tsx→Server

components/TodoList.tsx→Server

components/TodoItem.tsx→Server

components/AddTodoForm.tsx→Client

components/ToggleButton.tsx→Client

データベースへ接続したり、データを読み出したり表示を組み立てたりするのがServerの役割である。その為、データベースから取得したデータを利用して見出しやTODOの一覧を表示するのに必要なapp/todos/page.tsxやTodoList.tsx、TodoItem.tsxはサーバ側で動くServerComponentにした。またユーザからの入力を受けたり、クリックに反応したりするのがClientの役割である。その為、titleをStateで保存するAddTodoForm.tsxやクリックに反応してidをConsoleで表示するToggleButton.tsxはブラウザ側で動くClientComponentとして、コードの頭に“use client”;と記載した。


app/todo/page.tsxコード →
import { todos } from "@/lib/todos-data";
import { AddTodoForm } from "./components/AddTodoForm";
import { TodoList } from "./components/TodoList";

export default function TodoPage() {
    console.log("サーバで一覧を組み立てる");
    return (
        <main>
            <h1>TODO</h1>
            <AddTodoForm />
            <TodoList todos={todos} />
        </main>
    );
}


components/TodoList.tsxコード　→
import type { Todo } from "@/lib/types";
import { TodoItem } from "./TodoItem";

type TodoListProps = {
    todos: Todo[];
};


export function TodoList({ todos }: TodoListProps) {
    return (
      <ul>
        {todos.map((todo) => (<TodoItem key={todo.id} todo={todo}/>))}
      </ul>
    );

}


components/TodoItem.tsxコード　→
import type { Todo } from "@/lib/types";
import { ToggleButton } from "./ToggleButton"

type TodoItemProps = {
    todo: Todo;
};

export function TodoItem({ todo }: TodoItemProps) {
    return (
        <li>
           <strong>{todo.title}</strong>
           <ToggleButton id={todo.id} completed={todo.completed} />
        </li>
    )
}


components/AddTodoForm.tsxコード　→
"use client";

import { useState } from "react";

export function AddTodoForm() {
    const [title, setTitle] = useState<string>("");
    console.log("clientで実行");
    return (
        <section>
            <label>新しいTODO
                <input value={title} onChange={(event) => setTitle(event.target.value)} />
            </label>
            <p>入力中:{title}</p>
            <p>今回は入力の確認まで。追加・保存は第15回で行う。</p>
        </section>
    );
}


components/ToggleButton.tsxコード　→
"use client";

import { useState } from "react";

type ToggleButtonProps = {
    id: number;
    completed: boolean;
};

export function ToggleButton({ id:id, completed:initialCompleted }: ToggleButtonProps) {
    const [completed, setCompleted] = useState(initialCompleted);
    console.log(id)
    return (
    <button type="button"  onClick={() => setCompleted((current) => !current)}>
        {completed ? "完了" : "未完了"} 
    </button>
    );
}


確認結果　→
コードスペース上のログにはapp/todos/page.tsxに記載した「サーバで一覧を組み立てる」というログのみが表示され、デベロッパーツールを見るとAddTodoFormに記載した「Clientで実行」という文字がconsoleログとして表示された。
)
## Propsの型と境界を置いた理由
(ServerとClient間のデータは文字の並びにできる数値や文字列型しかやり取りができない為、あらかじめPropsの型を決めておくことで間違ったデータが送られた場合、エラーとして検出することができる為である。Next.jsではデフォルトでServerComponentになるため、Stateやクリックなどユーザによるイベントが発する際はClientComponentとして動かしたいため、“use client”;と入力し、境界を置いた。また境界を置くことで不要な処理をブラウザへ送らずに済むため、効率的な構成になる。

Props型のコード　→
type ToggleButtonProps = {
    id: number;
    completed: boolean;
};

確認結果　→
一時的にidに文字列を入力してみるとエラーが起こり、処理が止まった。
)
## 入力とクリックの確認
(入力すると「入力中」の横に同じ文字列が表示される。またTODOの横にある完了・未完了のボタンを押すと押したTODOのidがconsoleログとして表示される。

AddTodoForm.tsxコード　→
"use client";

import { useState } from "react";

export function AddTodoForm() {
    const [title, setTitle] = useState<string>("");
    console.log("clientで実行");
    return (
        <section>
            <label>新しいTODO
                <input value={title} onChange={(event) => setTitle(event.target.value)} />
            </label>
            <p>入力中:{title}</p>
            <p>今回は入力の確認まで。追加・保存は第15回で行う。</p>
        </section>
    );
}


ToggleButton.tsxコード　→
"use client";

import { useState } from "react";

type ToggleButtonProps = {
    id: number;
    completed: boolean;
};

export function ToggleButton({ id:id, completed:initialCompleted }: ToggleButtonProps) {
    const [completed, setCompleted] = useState(initialCompleted);
    console.log(id)
    return (
    <button type="button"  onClick={() => setCompleted((current) => !current)}>
        {completed ? "完了" : "未完了"} 
    </button>
    );
}

確認結果　→
入力すると「入力中」の横に同じ文字列が表示され、ボタンをクリックするとデベロッパーツールのConsoleに一件目のボタンを押すと１が、二件目のボタンを押すと２が表示された。またそれぞれのTODOのcompletedに応じてボタン内の文言が変わった。
)