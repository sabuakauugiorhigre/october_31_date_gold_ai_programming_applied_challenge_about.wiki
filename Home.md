# 1. テキスト表示コンポーネント  
Streamlitのテキスト表示では、**タイトル**や**ヘヘッダー**、**サブヘッダー**を表示するためのウィジェットがあります。  

>import streamlit as st  
>st.title("タイトル")   
>st.header("ヘッダー")  
>st.subheader("サブヘッダー")


* st.title() : ページタイトルを表示
* st.header() : ヘッダーを表示
* st.subheader() : サブヘッダーを表示




# 2. データ表示コンポーネント

**表**や**JSON**などのデータ形式を表示するためのウィジェットがあります。


>import streamlit as st  
>data = {  
>"A": [1, 2, 3],  
>"B": [6, 5, 4]  
>}  
>st.dataframe(data)  
>st.table(data)  
>st.json({"A": 1, "B": 2})

* st.dataframe() : データフレームをインタラクティブに表示
* st.table() : 静的なテーブルを表示
* st.json() : JSONを表示


# 3. 入力ウィジェット（インタラクティブコンポーネント）

ユーザーが操作できる**ボタン**や**リンク**のウィジェットがあります。

>import streamlit as st
>
>st.button("クリック"):  
>st.link_button("外部サイトへ", "https://www.example.com")  
>st.page_link("次のページへ", "次のページ")

* st.button() : ボタンを表示して、クリック時に処理をする
* st.link_button() : 外部URLへのリンクボタンを作成する
* st.page_link() :アプリ内の別ページへのリンクボタンを作成する


# 4. レイアウトコンポーネント

画面の**構造**や**配置**を**整理**するためのウィジェットがあります。

>import streamlit as st  
>
>st.columns(2)  
>st.sidebar.write("サイドバーの内容")  
>st.expander("詳細"):

* st.columns() : 複数カラムに分割
* st.sidebar : サイドバーに配置
* st.expander() : 折りたたみ可能な領域


# 5. ステータス表示コンポーネント

**処理状況**や**状態**をユーザーに知らせるウィジェットがあります。

>import streamlit as st  
>
>st.success("完了しました")  
>st.warning("注意してください")  
>st.error("エラーが発生しました")

* st.success() : 成功メッセージ
* st.warning() : 警告メッセージ
* st.error() : エラーメッセージ