My current research interests are mixed-precision algorithms and their related programming model and compiler optimization. They are aimed at massively improving the performance and robustness of large language model(LLM) and PDE solvers on modern domain-specific chip architectures (CPU and AI NPU). Previously, my research interests had been focusing on the high-order CFD methods for moving-boundary aeroacoustic problems.

● The Golden Medal Award(The Highest Team Award in Huawei Company, 2023)
● Company Software Elite Award (Huawei, 2023), and Best New Employee (Huawei 2012 Labs., 2022)
● First-class Sponsorship from China Scholarship Council (CSC, 2019)
● Best Paper Award for Graduation Design and University Outstanding Graduate (2014, NWPU)
● Meritorious Winner in the Mathematical Contest in Modeling (MCM2013, SIAM&COMAP, USA) 
● National Scholarship (2.2%, Ministry of Education of the People’s Republic of China, 2013) 

※ 2023.09 ~ now:  Principal Research Engineer, Compiler and Programming Language Lab.(CPL)
      Beijing Research Center, Huawei 2012 Labs., Beijing, China
      Research Topic: LLM operators, Mixed-precision Algorithms. The contributions include:
        ● Low-precision Robust Algorithms for LLM Transformer Operators compatible to Ascend AI NPU(Team Leader)
       The project is to analyze the numerical stability of LLM transformer operators like Flash Attention using backward error analysis and testing-based method. Based on the analysis results, we designed a fully low-precision(half) robust algorithm named PASA(“Pseudo-average Shifting Attention”) to leverage the Flash attention from the state-of-the-art single precision to half precision. It can support the Ascend AI NPU to release its maximum half-precision computing power in LLM inference. 
        ● Automatic Mixed-precision Code Generation and Compilation optimization using LLM (Team Leader)
         This is a “0-1” innovation project. It is aimed at exploiting the potential of LLM in mixed-precision code generation in compilation phases. The background problems include GPU rendering, AI inference and HPC. It is still in an early stage. 
※ 2021.04-2023.08:  Research Associate, Heterogeneous Programming Group
      Beijing Research Center, Huawei 2012 Labs., Beijing, China
       Research Topic: mixed-precision linear algebraic algorithms and HPC applications. The contributions include:
       ● Mixed-precision Algorithms of Dense Numerical Linear Algebra(NLA) (→ Huawei Connect 2021 Demo)
            The project is to accelerate dense LU decomposition with the powerful half-precision matrix computing units in Huawei Ascend AI NPU(Neural-network Processing Unit). The GMRES preconditioned by the half-precision LU factors is then employed for iterative refinement on Huawei Kunpeng CPU(ARM V8.2) to obtain double-precision solution. The main contribution is the development of a high-performance distributed solver for realistic problems (acoustic scattering, electromagnetic scattering). Hence, both the performance optimization and numerical stability is of great significance. The SYCL-based Huawei BiSheng C++ heterogeneous programming language is utilized to organize the computation on diversified computing units in a “host-device” and data-parallel manner. Experiments on boundary element method(BEM) simulation of airliner acoustic scattering reveal a performance gain(>18 times) compared to classical HPL solver on only CPU. The proof of concept(PoC) was finally selected as a keynote demo in Huawei Connect 2021. 
※ 2020.01-2020.04: Intern Researcher, Hisilicon Research Department
       Cambridge Research Center, Huawei Hisilicon, Cambridge, UK
        Research Topic: Scientific Computing. The internship work is to study the possibility of accelerating numerical solution of partial differential equations(PDE) with mixed-precision algorithms. Good outputs has been produced: four analysis reports and 1-D PDE benchmark case for mixed-precision algorithm analysis and test. 
