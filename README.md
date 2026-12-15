# 転写因子ネットワークの比較

2014 年のスクリプトです。転写因子のエッジリストと解析用 CSV を NetworkX で読み、次数や二部グラフとしての指標を比べます。新しい生物学的結論を出すパイプラインではなく、当時の表を処理するコードです。保守していません。Python 2 です。

## ファイル

- `analysis.py` `analysis2.py` `analysis3.py` `TF_Normal_Method.py` `TF137color.py` 集計と描画
- `analy-dict.py` `array.py` `analysisTIG_TF.py` `TIF_Edges_Tuple_to.py` 表の変換
- `TF_analysis.csv` `TFnew48_RESULT*.csv` `TIG_TF_Edges.tsv` 入力として同梱している表
- `anil.sh` まとめて回すシェル

`analysis.py` は同じディレクトリの `TF_analysis.csv` を開きます。
