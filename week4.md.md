# NP-Complete
```
是計算複雜度理論中，決定性問題的等級之一。NP完備是NP與NP困難問題的交集，是NP中最難的決定性問題，所有NP問題都可以在多項式時間內被歸約（reduce to）為NP完備問題。倘若任何NP完備問題得到多項式時間內的解法，則該解法就可應用在所有NP問題上，亦可證明NP問題等於P問題，然而目前為止並未發現任何能在多項式時間內解決NP完備問題的方法

```
![1](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a0/P_np_np-complete_np-hard.svg/1200px-P_np_np-complete_np-hard.svg.png)

## 著名NPC問題
```
●布林滿足問題
●N-puzzle問題（華容道問題）
●背包問題
●漢彌爾頓迴圈問題
●旅行推銷員問題
●子圖同構問題：（Subgraph isomorphism problem）
●子集合加總問題
●分團問題
●頂點覆蓋問題：（Vertex cover）
●獨立頂點集問題：（Independent set problem）
●圖著色問題
●踩地雷
```
### 變化流程圖
![2](https://upload.wikimedia.org/wikipedia/commons/thumb/8/89/Relative_NPC_chart.svg/600px-Relative_NPC_chart.svg.png)

### 折衷的解法
```
已知解NPC問題的演算法需要依照資料數量而定的超多項式（superpolynomial）時間

近似演算法：這類演算法可以快速發現離最佳解在一定差距內的次佳解。

亂數演算法：此類演算法可提供一亂數產生的輸入資料，讓本質上解答分佈均勻的受測程式可以有良好的求解效率。對於解答分佈不均勻的程式，則可以降低亂數程度以改變輸入資料。
特例：此演算法可以在題目呈獻某些特殊情況時快速得解。參數化複雜度（Parameterized complexity）可視為廣義的此類演算法。

啟發式演算法：這種演算法在許多時候可以產生理性解答（即運用評比或線索找出解），但無法保證它效率的良莠與解答的好壞程度。一個啟發式演算法的例子是用在圖著色問題以O（n log n）的貪婪演算法找次佳解，用在某些編譯器的暫存器組態階段上，此技術又叫圖著色全域暫存器組態（graph-coloring global register allocation）。每頂點視為一變數，每邊代表兩變數同時使用的情況，顏色則代表組態給每一變數的暫存器編號。由於大多數的RISC機器擁有大量通用暫存器，因此啟發式演算法很適合用來解這類題目。
```

