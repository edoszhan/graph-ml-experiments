# Graph Machine Learning Experiments

A comprehensive collection of graph machine learning implementations from academic coursework, demonstrating applications of modern ML frameworks and algorithms.

## Projects

### **Community Detection** (`community-detection/`)
- **Modularity Optimization**: Implementation of Louvain method for community detection using `scikit-network`
- **Technologies**: Python, NumPy, SciPy, scikit-network
- **Purpose**: Unsupervised community discovery in complex networks

### **Graph Neural Networks** (`gat/`, `gcn-graphsage/`)
- **Graph Attention Networks (GAT)**: Attention-based node classification on Cora dataset
- **Graph Convolutional Networks (GCN)**: Semi-supervised learning with GraphSAGE sampling
- **Technologies**: PyTorch, NumPy, scikit-learn, matplotlib
- **Purpose**: Node classification and representation learning on graph-structured data

### **Knowledge Graph Embeddings** (`knowledge-graph/`)
- **KG Embedding Models**: Implementation for FB15K237 dataset
- **Technologies**: PyTorch, NumPy, custom dataset classes
- **Purpose**: Entity and relation embedding for knowledge graph completion

### **Personalized PageRank** (`personalized-pagerank/`)
- **PPR Algorithm**: Custom implementation of personalized PageRank with iterative computation
- **Technologies**: Python, custom graph data structures
- **Purpose**: Node ranking and centrality analysis in directed graphs

## Tech Stack

- **Deep Learning**: PyTorch, CUDA support
- **Graph Libraries**: scikit-network, NetworkX
- **Scientific Computing**: NumPy, SciPy
- **Machine Learning**: scikit-learn
- **Visualization**: matplotlib
- **Data Processing**: Custom dataset classes, DataLoader

## Datasets Used

- **Cora**: Citation network for node classification
- **FB15K237**: Knowledge graph for entity linking
- **Karate Club**: Social network for community detection
- **Custom graphs**: Edge/node files for PageRank analysis
