## 按如下执行要求， 将输入内容转换为markdown table格式
1. 输入为extract content from pdf and doc.ipynb中的table_content
2. table_content提供了该表格的基本信息， 包括行号， 列号以及该单元格对应的文字
3. 其中要特别注意合并单元格中的内容的格式， 需要通过换行符以及连续的多个空格识别出该内容是可以根据内容主体分为多个独立的单元格，尽管内容通过空格等分割的形式写在一起了
4. 上述转换过程请使用prompt engineering， 交给llm去解析， 而不是通过coding的方式, 将prompt 输出为文件 prompt.md 
5. 输出为markdown table.  该table包含所有的输入table内容， 包括拆分合并单元格的cells以及大模型通过解析合并单元格的内容获得到的cells， 不包括解析过程说明