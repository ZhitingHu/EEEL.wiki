This is an *incomplete* implementation of the paper:

Zhiting Hu, Poyao Huang, Yuntian Deng, Yingkai Gao, and Eric Xing: ``Entity Hierarchy Embedding'', (ACL 2015).

* Run `make` for compilation. You may have to first install the third-party libraries (e.g., glog, gflags)
* `data/` provides two example toy datasets
* `scripts/` provides the scripts for training the model and analyzing the results

Notes:

* The current path-finding functionality (`src/hierarchy.cpp:FindPathBetweenEntities`) is incomplete (incorrect). Please refer to the paper for the correct method. We'd clean up and release the complete version soon.