# Dial-Sheaflet

***Towards Directed Hypergraph Learning: Hypergraph Neural Networks with Directional Sheaflets***

*AAAI 2027*

## Abstract

Directed hypergraphs provide a natural representation for many real-world systems whose interactions are both higher-order and directional, such as chemical reactions and information propagation. Existing directed hypergraph neural networks, however, are mainly built upon message passing or diffusion mechanisms, which tend to emphasize low-frequency smoothness while attenuating localized directional discrepancies. Such discrepancies are often essential, as they encode tail-head asymmetries, propagation boundaries, and role heterophily within directed hyperedges. In this paper, we propose **Dial-Sheaflet**, a hypergraph neural network framework with directional sheaflets for directed hypergraph learning. Dial-Sheaflet builds on directed hypergraph cellular sheaves, where complex-valued restriction maps encode asymmetric tail-head transport and induce a Hermitian sheaf Laplacian with a real, ordered spectrum. This spectrum enables the construction of directional sheaflets, which decompose sheaf-valued signals into complementary low- and high-frequency components. To learn from these components adaptively, Dial-Sheaflet further introduces scale-specific real-valued stalk gates and semantic channel transformations, allowing band-wise feature adaptation without introducing arbitrary learnable complex phase rotations. Extensive experiments on node classification over real-world and synthetic directed hypergraph datasets, as well as hyperedge classification on molecular reaction datasets, demonstrate the effectiveness and advantages of Dial-Sheaflet in capturing higher-order directional structures.

## Authors

Ruiting Zhao\*, Alessio Borgi\*, Emanuele Mule\*, Stefano Fiorini, Pietro Lio, Ming Li (corresponding author)

*\*Equal contribution*

## Repository Contents

- `Appendix_AAAI2027.pdf` — Technical appendix of the paper (extended related work, notation summary, mathematical proofs, algorithm and complexity analysis, experimental details, and hyperparameter sensitivity analyses).

## Contact

For questions about the paper, please contact Ruiting Zhao (zrt216921@zjnu.edu.cn), Alessio Borgi (ab3352@cam.ac.uk), or Ming Li (mingli@zjnu.edu.cn).
