# blockchain-lab2
区块链与数字货币 大作业2 图算法与社交网络分析
# 1. 实验问题设计与实际意义
## 1.1 实验背景与数据集概述
  本实验完全沿用大作业1 TuGraph 图数据库操作中已经建立好的图模型与数据集。  
实验数据采用金融交易数据集，其中包含两个核心文件：存储**交易节点属性**的elliptic_txs_classes.csv（包含txId、class等字段）以及存储资金流转关系的**边数据**elliptic_txs_edgelist.csv。  
图模型中包含顶点标签Transaction和边标签Transfer。本实验将直接在此基础上，使用TuGraph的Web控制台查询模块以及Python工具执行相关的图算法分析。
## 1.2	核心问题设计
### 问题一（路径查找算法应用）：比特币资金链追溯与非法洗钱路径检测
若已知某个节点A为确定的非法交易（class=2），另一个节点B为合法的交易所地址（class=1），设计如何通过algo.shortestPath或algo.allShortestPaths算法，查找资金是如何从非法源头流入合法体系的。
### 问题二（标签传播LPA算法应用）：基于行为相似性的未知交易洗钱团伙识别
利用标签传播算法（LPA），根据已知非法交易节点（class=2）的结构密集连接关系，扩散传播标签，进而预测和归类未知交易节点（class=3）是否属于高风险洗钱社区。
# 2 路径查找算法实验
## 2.1 实验原理
**路径查找算法**用于探查图形网络中两个特定节点之间的关联路径。在本实验的金融数据场景下，通过算法查找一个已知异常节点与另一个目标节点之间的连接链路，能够算出资金流转最少需要经过的步骤，并定位具体的中间交易节点，为资金追溯提供直接的链路依据。
## 2.2 实验对象的发现与锁定
在开展精确路径查找分析前，需要首先从海量交易数据中识别出具有典型特征的风险流转链条，以确定实验的起点与终点。
### 全网多层交易链路盲查
为了宏观观察数据集中是否存在深层资金流转行为，在不指定任何特定账户ID的情况下盲查全网3层的有向转账关系的命令，试图提取出所有跨越4个节点的完整资金链。
```cypher
MATCH p=(a:transaction)-[:transfer]->(b:transaction)-[:transfer]->(c:transaction)-[:transfer]->(d:transaction)
RETURN a.txId AS start_tx,
       b.txId AS middle_tx1,
       c.txId AS middle_tx2,
       d.txId AS end_tx
LIMIT 10
```

<img width="1908" height="882" alt="4e6c0bd482af69bdc4ab17681265f953" src="https://github.com/user-attachments/assets/44545d55-1a23-4d9e-9a2f-671576756e08" />

系统在表格中成功返回了多条3层转账链路。其中结果第一行展现了一条极为清晰的资金沉淀链条：资金从初始账户3181出发，经由199591902和288550776的层层过渡，最终流入了末端账户288734134。这条链条表现出高度的可疑聚集特征，故被选定为实验目标。
### 源头节点风险属性的验证
进一步，对数据集中所有官方标记为非法交易（class = "2"）的黑名单账户进行抽样检索也进一步证明了盲查出的初始账户3181是否确实存在合规风险。
```cypher
MATCH (n:transaction)-[:transfer]->()
WHERE n.class = "2"
RETURN DISTINCT n.txId, n.class
LIMIT 20;
```
<img width="1908" height="882" alt="ea899591db229b581323d6ee964d7cd0" src="https://github.com/user-attachments/assets/5fe5841a-5d2a-4053-b518-a3ac9df3e657" />

系统在表格中成功返回了符合条件的异常节点列表，可以清晰地看到交易ID为3181的节点，其对应的class属性为2。因此，本实验选择将该节点作为可疑资金的流转起点，去探查它与目标交易节点288734134之间的关联。
## 2.3 实验过程及分析
本实验分别输入了三条具有不同分析侧重点的Cypher查询语句
### 2.3.1 特定步长路径发现
```cypher
MATCH p=(a:transaction {txId: 3181})-[ :transfer*3]->(y:transaction {txId: 288734134})
RETURN p 
LIMIT 10
```
该命令用于检索两节点之间步长在3层以内的流转路径，并在前端界面直观地画出点线关系图。
<img width="1908" height="882" alt="64db230de2d3a06dec5d6634043a492f" src="https://github.com/user-attachments/assets/3a24e717-d968-4aab-8f79-3810e2d1d188" />

结果表明，交易节点3181与目标节点288734134之间并非直接相连，而是需要通过多个中间节点进行资金传递。图中圆圈代表交易节点，带有方向的箭头线段代表资金转账方向，直观反映了资金在网络中的流转轨迹。
### 2.3.2 查找所有最短路径（allShortestPaths）
```Cypher
MATCH (x:transaction {txId: 3181}), (y:transaction {txId: 288734134})
WITH x, y
CALL algo.allShortestPaths(x, y)
YIELD nodeIds, relationshipIds, cost
RETURN nodeIds, relationshipIds, cost
```
该命令用于调用内建图算法，全局检索两节点之间所有并行的、转账步数最少的最短路径。
<img width="1908" height="882" alt="bc621c17bb6904beabfe4793ecd10c4b" src="https://github.com/user-attachments/assets/e838189c-ac66-4ed2-8133-2f90817450f1" />

执行algo.allShortestPaths算法后，系统以表格形式返回了所有可能的最短路径。
**cost（流转成本）** 显示该数值为3，表明资金最少需要经过3次转账关系才能到达目标节点。
**nodeIds（节点路径序列）** 输出了具体的内部节点ID序列（例如[2, 119431, 166950, 167283]）。这表明资金在图结构中是通过这组特定的中间节点完成过渡的，能够帮助风控人员精确锁定链条中的中间账户。

### 2.3.3 查找单一最短路径及统计指标（shortestPath）
```Cypher
MATCH (x:transaction {txId: 3181}), (y:transaction {txId: 288734134})
WITH x, y
CALL algo.shortestPath(x, y)
YIELD nodeCount, totalCost, path
RETURN nodeCount, totalCost, path
```
该命令用于快速获取该条最短路径的全局统计信息，包括路径包含的节点总数、总步长以及路径序列明细。
<img width="1908" height="882" alt="d3879f774861a9184289104fdec39317" src="https://github.com/user-attachments/assets/246b2fd3-9d8f-4e59-a520-3504960a02be" />

执行algo.shortestPath算法后，系统返回了单条最短路径的定量统计指标。
**nodeCount（路径节点总数）** 返回结果为4，代表包含起点和终点在内，该条最短流转路径共涉及4 个交易节点。
**totalCost（总成本）** 返回结果为3，代表该路径包含了3 次边跳跃（即转账关系）。
**path（完整路径明细）** 结果以点（V）和边（E）交替的序列形式详细记录了流转轨迹（如[V[2], E[2_166737...], V[166737]...]），为资金链的追溯提供了最直接的路径结论。 

# 3 标签传播算法（LPA）实验
## 3.1 实验原理
**标签传播算法（LPA）** 是一种基于图结构的半监督聚类算法。其核心思想是在图网络中，节点的标签由其邻居节点的标签决定，具有密集连接关系的节点在算法迭代中倾向于形成一个相同的标签社区。

在本实验的金融数据场景下，数据集中存在大量未分类的未知交易节点（标记为unknown）。由于存在风险的交易节点在资金往来上通常具有高度的群体聚集性和行为相似性，本实验引入LPA 算法。该算法通过在无向图网络中相互传递和更新社区标签，能够将频繁互动的未知节点与已知节点归入同一个社区。算法结束（收敛）后，通过统计每个社区内部已知节点的构成情况，可以评估该社区的风险程度，从而实现对未知节点风险的批量预测与快速筛选。

## 3.2 Python 代码实现
本实验使用Python编写独立脚本，利用pandas进行数据处理，调用networkx算法库执行异步标签传播社区发现（asyn_lpa_communities），并使用matplotlib导出结果图表。核心代码实现如下：
> **Python**
```python
import pandas as pd
import networkx as nx
import matplotlib.pyplot as plt

# 1. 读取交易边数据与类别属性数据
edges = pd.read_csv(r"D:\tugraph\elliptic_txs_edgelist.csv")
classes = pd.read_csv(r"D:\tugraph\elliptic_txs_classes.csv")

# 2. 构建无向交易网络图
G = nx.from_pandas_edgelist(
    edges, source="txId1", target="txId2", create_using=nx.Graph()
)

# 3. 运行异步标签传播算法进行社区划分
communities = list(nx.algorithms.community.asyn_lpa_communities(G, seed=42))

# 4. 统计每个社区内的节点总数，以及正常(1)、异常(2)、未知(unknown)节点的分布情况
summary = assignments.groupby("community_id").agg(
    node_count=("txId", "count"),
    unknown_count=("class", lambda x: (x == "unknown").sum()),
    class_1_count=("class", lambda x: (x == "1").sum()),
    class_2_count=("class", lambda x: (x == "2").sum())
).reset_index().sort_values("node_count", ascending=False)

# 5. 将大社区中的前200个节点提取出来进行关系图绘制
plt.figure(figsize=(12, 8))
pos = nx.spring_layout(subG, seed=42)
nx.draw_networkx_nodes(subG, pos, node_size=80, node_color=node_colors, cmap=plt.cm.Set3)
nx.draw_networkx_edges(subG, pos, alpha=0.3, arrows=False)
plt.savefig(r"D:\tugraph\lpa_community_visualization.png", dpi=200)
```
## 3.3 实验操作展示
在Windows PowerShell 环境中实际运行该Python 脚本后，程序依次输出并生成了对应的终端日志、统计表格和关系图片。

<img width="1730" height="923" alt="8be4ac53b5965b0c2a905aca133f506b" src="https://github.com/user-attachments/assets/fb6ad904-683a-46ca-a5d9-9a68f0cfdc52" />

<img width="1730" height="923" alt="d8bf3f4b64e5aa8e07a84316c4d92b0c" src="https://github.com/user-attachments/assets/4e40d847-9203-471e-a811-e33b0e0d3135" />

<img width="1920" height="815" alt="ffdaf42287df6cba6b537a41140babc5" src="https://github.com/user-attachments/assets/68d66d2a-87e9-4221-abce-886166a3ee62" />

终端日志中输出了图的基本规模以及算法划分出的总社区数，程序计算完成后，输出了规模前10 的社区统计情况，并将全量数据保存为lpa_community_summary.csv与lpa_community_assignments.csv两个文件。程序自动提取了前几个大社区的节点，并利用力导向布局（Spring Layout）绘制并保存了关系连线图，对应产生的结果文件lpa_community_visualization.png。

**节点社区映射表**：该表格精准记录了数据集中每一个独立交易节点（txId）在算法收敛后被分配的社区标识（community_id），并交叉关联了其原始类别标签（如unknown或2）。
[lpa_community_assignments.csv](./lpa_community_assignments.csv)

**社区多维特征统计摘要表**：该表以社区规模（node_count）降序排列，清晰罗列了各社区内部未知节点（unknown_count）、合法节点（class_1_count）以及非法风险节点（class_2_count）的全局绝对数量分布。
[lpa_community_summary.csv](./lpa_community_summary.csv)

**局部社区结构可视化图**：该图利用力导向布局算法，将网络中规模居前的紧密核心聚类圈子进行了图形化渲染，图中不同色块的圆形斑点代表被算法贴上不同社区标签的交易账户。
<img width="1900" height="1314" alt="lpa_community_visualization" src="https://github.com/user-attachments/assets/6fd6a053-668a-4614-9d57-ddfc6a52d068" />

## 3.4 实验结果分析
从全局图网络的构建指标来看，网络中节点与边的规模庞大，而LPA 算法在数轮异步迭代后成功收敛并划分出了大量异质化的社区圈子，这在客观上证实了基于比特币等区块链衍生出的金融交易网络存在着极强的“同质聚类”现象，即资金在流转时倾向于在某些特定的账户群落内部进行高频流转，而非全网均匀分布。

进一步深入分析社区特征摘要表中的底层数据，可以发现网络中表现出极其显着的**风险隔离性**与**高危聚集性**。在社区规模最大的community_id = 29042中，整个圈子共包含297 个交易节点，其中已知的合法节点（class_1）数量为0，而官方已标记的非法风险节点（class_2）高达276 个，这意味着该社区是一个极为纯净的“黑名单洗钱犯罪团伙”；依据标签传播算法的邻居决定论，该社区中剩余的21 个未知节点（unknown）由于在结构上被大批量的已知黑账户深度包围且存在着密集的资金纠缠，在风控管理中应被直接判定为“极高风险疑似目标”，实现精准的存量穿透。

与此形成鲜明对比的是，诸如community_id = 14447的大社区，其内部包含的158 个节点全部为未知节点或未见异常节点，异常节点数量为0，表明该区域属于**相对健康的常规交易密集区**。这种两极分化的社区分布特征不仅有力地证明了LPA 算法在不依赖样本类别特征的前提下、纯粹依靠结构信息提取风险特征的优异性能，也为金融机构提供了从“孤立账户审计”向“多维社区联邦审计”跨越的全新风控范式。

最后，结合导出的网络关系可视化图进行多维印证，图中的节点根据算法切分的社区标识被渲染为浅绿、浅黄、粉红、橘红等多种异质化色块。从几何空间分布来看，相同颜色的节点在力导向算法的牵引下表现出极强的向心凝聚力，相互之间通过密集的灰色流转边交织组合成为一个个边界相对清晰的独立群落；而整个拓扑图的中心区域，更是清晰地展现出了一个由淡黄色节点构成、结构紧凑且连接频次极高的核心资金交换圈。上述视觉特征在空间维度层面上，直观、有力地确证了本地Python 代码在执行LPA 算法时，能够极其敏锐地捕获到金融网络中那些隐藏的、频繁互动的非法或合法交易合伙，达到了辅助宏观金融合规审查与微观团伙挖掘的实验预期效果。

# 4 学习和使用TuGraph 平台的感受
通过本次实验对TuGraph 图数据库平台的实际操作，我不仅掌握了图数据的基本分析流程，也对图数据库在风控和数据审计领域的实际应用价值有了更切身的体会。

首先，TuGraph 平台的可视化Web 界面极大地降低了新手的上手门槛。在实验的前期准备阶段，通过浏览器直观地进行顶点标签（Vertex）与边标签（Edge）的创建，并能直接通过下拉菜单建立点与边之间的映射关系，整个图建模和数据导入的流程非常顺畅，数据的导入状态反馈也足够清晰。

其次，在Cypher 查询语言的实际编写中，我深刻感受到了图数据库在处理多层关联数据时的天然优势。在路径查找实验中，如果使用传统的关系型数据库查询多层转账链路，需要对同一个关系表进行多次的自连接查询，这不仅代码逻辑冗长，在面对大数据集时也会遭遇严重的性能瓶颈。而使用Cypher 语言，只需要用非常直观的有向箭头即可轻松表达多层流转关系。控制台在执行查询后，能够瞬间以表格或点线图形式展示出完整的资金流转链路，这种高效率和直观的可视化效果给我留下了深刻的印象。

最后，这次实验让我完成了从“关系型表格思维”到“网络图结构思维”的转变。掌握TuGraph 的使用，不仅让我学会了一款高性能图数据库的操作，更让我理解了如何利用图结构去穿透错综复杂的数据关系、快速锁定高风险可疑目标的风控数据分析逻辑，是一次收获颇丰的实践经历。
