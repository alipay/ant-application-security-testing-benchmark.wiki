还在持续更新中～～ 

### 评价体系
![20230823174138](https://github.com/alipay/ant-application-security-testing-benchmark/assets/129351704/c457b583-9275-4b26-8f01-a16a277948c1)
  
### CASE对照表 
普通类case为应该检出的真实有漏洞的case，case名称后不带下划线的都是该类case  
另一类case为实际无漏洞但是看起来很像有漏洞的case，易被引擎检出，case名称带下划线的为该类case  

| **url** | **status** | **case编号** | **检测场景** |
| --- | --- | --- | --- |
| /case021 | 1 | aTaintCase021 | simpleName |
| /case021-2 | 1 | aTaintCase021_2 | simpleName |
| /case021-3 | 1 | aTaintCase021_3 | Static variable |
| /case022 | 1 | aTaintCase022 | Object |
| /case022-2 | 1 | aTaintCase022_2 | Object setA getB |
| /case023 | 1 | aTaintCase023 | char |
| /case023-2 | 1 | aTaintCase023_2 | char |
| /case024 | 1 | aTaintCase024 | map |
| /case024-2 | 1 | aTaintCase024_2 | map |
| /case025 | 1 | aTaintCase025 | queue |
| /case025-2 | 1 | aTaintCase025_2 | queue |
| /case026 | 1 | aTaintCase026 | Multilayer map |
| /case026-2 | 1 | aTaintCase026_2 | Multilayer map |
| /case011/{cmd} | 1 | aTaintCase011 | astTaintCase-simpleName |
| /case0110 | 1 | aTaintCase0110 | astTaintCase-Arrayaccess |
| /case0111 | 1 | aTaintCase0111 | astTaintCase-Arrayaccess |
| /case0112 | 1 | aTaintCase0112 | astTaintCase-argument+arrayaccess |
| /case0113 | 1 | aTaintCase0113 | astTaintCase-classinstance + initfix |
| /case0114 | 1 | aTaintCase0114 | astTaintCase-MethodInvocation+MethodInvocation |
| /case0115 | 1 | aTaintCase0115 | astTaintCase-MethodInvocation+arguments |
| /case0116 | 1 | aTaintCase0116 | astTaintCase-MethodInvocation+expression+arguments |
| /case0117 | 1 | aTaintCase0117 | astTaintCase-Arrayaccess |
| /case0118/{type}/{cmd} | 1 | aTaintCase0118 | astTaintCase-WhileStatement |
| /case012/{cmd} | 1 | aTaintCase012 | astTaintCase-InfixExpression |
| /case0127/{cmd} | 1 | aTaintCase0127 | astTaintCase-forstatement |
| /case0128/{cmd} | 1 | aTaintCase0128 | astTaintCase-DoStatement |
| /case0129/{cmd} | 1 | aTaintCase0129 | astTaintCase-CastExpression |
| /case013/{cmd} | 1 | aTaintCase013 | astTaintCase-MethodInvocation |
| /case0130/{url} | 1 | aTaintCase0130 | astTaintCase-ThisExpression |
| /case0131/{url} | 1 | aTaintCase0131 | ThisExpression+anonymous |
| /case0132/{url} | 1 | aTaintCase0132 | ThisExpression+lmbda |
| /case0133/{url} | 1 | aTaintCase0133 | ternary operator |
| /case0134/{cmd}/{methodname} | 1 | aTaintCase0134 | 反射调用 |
| /case0135/{cmd} | 1 | aTaintCase0135 | PrefixExpression |
| /case0136/{cmd} | 1 | aTaintCase0136 | PostfixExpression |
| /case0137/{cmd} | 1 | aTaintCase0137 | sourceSinkACase-char |
| /case0138/{cmd} | 1 | aTaintCase0138 | sourceSinkACase-byte |
| /case0139/{cmd} | 1 | aTaintCase0139 | sourceSinkACase-long |
| /case014/{cmd} | 1 | aTaintCase014 | MethodInvocation+InfixExpression |
| /case0140 | 1 | aTaintCase0140 | sourceSinkACase-map |
| /case0141 | 1 | aTaintCase0141 | sourceSinkACase-list |
| /case0142 | 1 | aTaintCase0142 | sourceSinkACase-list |
| /case0143 | 1 | aTaintCase0143 | sourceSinkACase-list |
| /case0144/{cmd} | 1 | aTaintCase0144 | sourceSinkACase-byte |
| /case0145/{cmd} | 1 | aTaintCase0145 | sourceSinkACase-Integer |
| /case0146/{cmd} | 1 | aTaintCase0146 | sourceSinkACase-Long |
| /case0147/{cmd} | 1 | aTaintCase0148 | sourceSinkACase-Character |
| /case0149 | 1 | aTaintCase0149 | sourceSinkACase-String[] |
| /case015/{cmd} | 1 | aTaintCase015 | ifStatement |
| /case0150 | 1 | aTaintCase0150 | array+castexpression |
| /case0151 | 1 | aTaintCase0151 | sourceSinkACase-byte[] |
| /case0152 | 1 | aTaintCase0152 | trystatement |
| /case0153 | 1 | aTaintCase0153 | sourceSinkACase-methodInvocation |
| /case0154 | 1 | aTaintCase0154 | sourceSinkACase-methodInvocation |
| /case0155 | 1 | aTaintCase0155 | sourceSinkACase-simpleName |
| /case0156/{url} | 1 | aTaintCase0156 | castexpression |
| /case0157/{url} | 1 | aTaintCase0157 | 变量赋值表达式直接引入而不是import |
| /case0158 | 1 | aTaintCase0158 | VariableDeclaration |
| /case0159 | 1 | aTaintCase0159 | castexpression+digitwise operation |
| /case016/{type}/{cmd} | 1 | aTaintCase016 | Switch |
| /case0160 | 1 | aTaintCase0160 | sourceSinkACase-classInstance |
| /case0161 | 1 | aTaintCase0161 | VariableDeclaration+methodInvocation |
| /case0162 | 1 | aTaintCase0162 | array+methodInvocation |
| /case0163 | 1 | aTaintCase0163 | arguments |
| /case0164 | 1 | aTaintCase0164 | VariableDeclaratio+byte[] |
| /case0165 | 1 | aTaintCase0165 | array+arguments |
| /case0166 | 1 | aTaintCase0166 | sourceSinkACase-methodInvocation |
| /case0167 | 1 | aTaintCase0167 | simpleName+arguments |
| /case0168 | 1 | aTaintCase0168 | simpleName |
| /case0169 | 1 | aTaintCase0169 | simpleName+expression |
| /case017 | 1 | aTaintCase017 | LambdaExpression |
| /case0170 | 1 | aTaintCase0170 | simpleName+expression |
| /case0171 | 1 | aTaintCase0171 | simpleName+array |
| /case0172 | 1 | aTaintCase0172 | simpleName |
| /case0173 | 1 | aTaintCase0173 | methodInvocation+methodInvocation |
| /case0174 | 1 | aTaintCase0174 | simpleName+expression |
| /case0175 | 1 | aTaintCase0175 | simpleName+array |
| /case0176 | 1 | aTaintCase0176 | simpleName+expression |
| /case0177 | 1 | aTaintCase0177 | simpleName+expression |
| /case0178 | 1 | aTaintCase0178 | simpleName+expression |
| /case0179 | 1 | aTaintCase0179 | simpleName+expression |
| /case018/{cmd} | 1 | aTaintCase018 | MethodInvocation+array |
| /case0180 | 1 | aTaintCase0180 | simpleName+arguments |
| /case0181 | 1 | aTaintCase0181 | sourceSinkACase-methodInvocation+classInstance |
| /case0182 | 1 | aTaintCase0182 |  |
| /case0183 | 1 | aTaintCase0183 |  |
| /case0184 | 1 | aTaintCase0184 |  |
| /case0185 | 1 | aTaintCase0185 |  |
| /case0186 | 1 | aTaintCase0186 |  |
| /case0187 | 1 | aTaintCase0187 |  |
| /case0188 | 1 | aTaintCase0188 |  |
| /case0189 | 1 | aTaintCase0189 |  |
| /case019 | 1 | aTaintCase019 | VariableDeclarationStatement |
| /case0190 | 1 | aTaintCase0190 |  |
| /case0191 | 1 | aTaintCase0191 |  |
| /case0192 | 1 | aTaintCase0192 |  |
| /case0193 | 1 | aTaintCase0193 |  |
| /case0194 | 1 | aTaintCase0194 |  |
| /case0195 | 1 | aTaintCase0195 | classinstance |
|  |  |  |  |


























































































































































































































































































































































































































































































































































































































































































































































































































































