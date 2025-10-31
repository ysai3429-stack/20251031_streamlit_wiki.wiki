# streamlit@wiki
### テキスト表示コンポーネント  
1. **st.title()**  
  ページ全体のタイトルを表示する。  

    <コード例>
    _st.title_("これはタイトルです。")  

2. **st.write()**  
  最も汎用的な関数で、文字列や数値、DataFrame など多くの形式のデータを表示できる。

    <コード例>  
    _st.write_("これは通常のテキストです。")  

3. **st.markdown()**  
   markdown形式でテキストをフォーマットして表示する。  

    <コード例>  
    _st.markdown_("これは**markdown**で書かれたテキストです。")

### データ表示コンポーネント
1. **st.table()**  
   静的な表を表示する。

   <コード例>  
   data = {
    '商品名': ['りんご', 'バナナ', 'オレンジ'],  
    '価格': [100, 80, 120],  
    '在庫数': [50, 30, 70]  
}  
df = pd.DataFrame(data)  
_st.table_(df)

2. **st.line_chart()**  
   折れ線グラフを表示する。

   <コード例>  
   data = pd.DataFrame({  
    'Sales': [100, 150, 200, 250, 300],  
    'Month': ['Jan', 'Feb', 'Mar', 'Apr', 'May']  
})  
data.set_index('Month', inplace=True)  
_st.line_chart_(data)

3. **st.image()**
   画像を表示する。

   <コード例>  
   _st.image_("sample.jpg")  

### 入力ウィジェット（インタラクティブコンポーネント）  
1. **st.text_input()**  
   1行のテキスト入力を受け付ける。

   <コード例>  
   name = _st.text_input_("名前を入力してください")   
   st.write(f"こんにちは、{name}さん！")   

2. **st.selectbox()**  
   単一の選択肢を選ぶ。

   <コード例>  
   fruit_list = ["りんご", "バナナ", "いちご"]  
   selected_fruit = _st.selectbox_("好きな果物を選んでください", fruit_list)  
   st.write(f"あなたが選んだのは{selected_fruit}ですね。")   

3. **st.button()**  
   クリックイベントをトリガーする。  

   <コード例>  
   if _st.button_("クリックしてください"):  
    st.write("ボタンがクリックされました！")  

### レイアウトコンポーネント  
1. **st.columns()**  
   複数の列を横に並べて表示する。

   <コード例>  
   col1, col2, col3 = _st.columns_(3)

    with col1:
        st.header("左")
        st.write("左側のコンテンツ")

    with col2:
        st.header("中央")
        st.write("中央のコンテンツ")

    with col3:
        st.header("右")
        st.write("右側のコンテンツ")

2. **st.container()**  
   ページ内の特定の場所にまとめてウィジェットを描画できる。

   <コード例>  
   container = _st.container_()  
   container.write("この部分はコンテナ内にあります")  

3. **st.expander()**  
   折り畳み可能なコンテナ。  

   <コード例>  
   with _st.expander_("詳細を見る"):  
    st.write("ここに詳細情報を表示")  

### ステータス表示コンポーネント  
1. **st.status()**
   複数ステップの進行状況をまとめて表示できるUI。  

   <コード例>  
   with _st.status_("データ処理を開始します...", expanded=True) as status:
    st.write("① データを読み込み中...")
    time.sleep(1)

    st.write("② 前処理を実行中...")
    time.sleep(1)

    st.write("③ 結果を出力中...")
    time.sleep(1)

    status.update(label="完了しました", state="complete", expanded=False)  

2. **st.progress()**
   進行度を％で表示するバー。

   <コード例>  
   progress = _st.progress_(0)  
   for i in range(100):  
       time.sleep(0.02)  
       progress.progress(i + 1)  
   st.success("完了しました！")  

3. **st.spinner()**
   重い処理の間にスピナーを表示。

   <コード例>  
   with _st.spinner_("モデルをロード中..."):  
    time.sleep(2)  
   st.success("ロード完了！")  

