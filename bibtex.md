OpenAI's deep research
* download as markdown through ChatGPT Exporter

Question: given a .bib file, how to automatically check if all entries are valid? not halluciated ones?

## prompt

Please verify the following BibTeX entry for accuracy by checking it against authoritative sources (e.g., the publisher’s official website, DOI, Google Scholar, DBLP, or Semantic Scholar). Confirm whether the title, authors, journal/conference name, volume, number, pages, year, and DOI (if present) are correct. If there are any inaccuracies or missing fields, please provide the corrected BibTeX entry.


See also [[citation]]
* find and manage bibtex entries within VS Code: BibTeX Manager Extension

```
@inproceedings{yan2016proposal,
  title={A proposal to OpenMP for addressing the CPU oversubscription challenge},
  author={Yan, Yonghong and Hammond, Jeff R and Liao, Chunhua and Eichenberger, Alexandre E},
  booktitle={OpenMP: Memory, Devices, and Tasks: 12th International Workshop on OpenMP, IWOMP 2016, Nara, Japan, October 5-7, 2016, Proceedings 12},
  pages={187--202},
  year={2016},
  organization={Springer International Publishing}
}

@inproceedings{lin2017automatically,
  title={Automatically optimizing stencil computations on many-core NUMA architectures},
  author={Lin, Pei-Hung and Yi, Qing and Quinlan, Daniel and Liao, Chunhua and Yan, Yongqing},
  booktitle={Languages and Compilers for Parallel Computing: 29th International Workshop, LCPC 2016, Rochester, NY, USA, September 28-30, 2016, Revised Papers 29},
  pages={137--152},
  year={2017},
  organization={Springer International Publishing}
}

@inproceedings{liao2008evaluating,
  title={Evaluating OpenMP on chip multithreading platforms},
  author={Liao, Chunhua and Liu, Zhenying and Huang, Lei and Chapman, Barbara},
  booktitle={OpenMP Shared Memory Parallel Programming: International Workshops, IWOMP 2005 and IWOMP 2006, Eugene, OR, USA, June 1-4, 2005, Reims, France, June 12-15, 2006. Proceedings},
  pages={178--190},
  year={2008},
  organization={Springer Berlin Heidelberg}
}

@article{tiwari2011auto,
  title={Auto-tuning full applications: A case study},
  author={Tiwari, Ananta and Hollingsworth, Jeffrey K and Chen, Chun and Hall, Mary and Liao, Chunhua and Quinlan, Daniel J and Chame, Jacqueline},
  journal={The International Journal of High Performance Computing Applications},
  volume={25},
  number={3},
  pages={286--294},
  year={2011},
  publisher={SAGE Publications Sage UK: London, England}
}

@inproceedings{diniz2017pragma,
  title={Pragma-controlled source-to-source code transformations for robust application execution},
  author={Diniz, Pedro C and Liao, Chunhua and Quinlan, Daniel J and Lucas, Robert F},
  booktitle={Euro-Par 2016: Parallel Processing Workshops: Euro-Par 2016 International Workshops, Grenoble, France, August 24-26, 2016, Revised Selected Papers 22},
  pages={660--670},
  year={2017},
  organization={Springer International Publishing}
}

@inproceedings{liao2017dataracebench,
  title={DataRaceBench: a benchmark suite for systematic evaluation of data race detection tools},
  author={Liao, Chunhua and Lin, Pei-Hung and Asplund, Joshua and Schordan, Markus and Karlin, Ian},
  booktitle={Proceedings of the International Conference for High Performance Computing, Networking, Storage and Analysis},
  pages={1--14},
  year={2017}
}

@article{liao2010semantic,
  title={Semantic-aware automatic parallelization of modern applications using high-level abstractions},
  author={Liao, Chunhua and Quinlan, Daniel J and Willcock, Jeremiah J and Panas, Thomas},
  journal={International Journal of Parallel Programming},
  volume={38},
  pages={361--378},
  year={2010},
  publisher={Springer US}
}

@inproceedings{lin2018runtime,
  title={Runtime and memory evaluation of data race detection tools},
  author={Lin, Pei-Hung and Liao, Chunhua and Schordan, Markus and Karlin, Ian},
  booktitle={Leveraging Applications of Formal Methods, Verification and Validation. Verification: 8th International Symposium, ISoLA 2018, Limassol, Cyprus, November 5-9, 2018, Proceedings, Part II 8},
  pages={179--196},
  year={2018},
  organization={Springer International Publishing}
}

@inproceedings{stoltzfus2018data,
  title={Data placement optimization in GPU memory hierarchy using predictive modeling},
  author={Stoltzfus, Larisa and Emani, Murali and Lin, Pei-Hung and Liao, Chunhua},
  booktitle={Proceedings of the Workshop on Memory Centric High Performance Computing},
  pages={45--49},
  year={2018}
}

@inproceedings{lin2015experiences,
  title={Experiences of using the OpenMP accelerator model to port DOE stencil applications},
  author={Lin, Pei-Hung and Liao, Chunhua and Quinlan, Daniel J and Guzik, Stephen},
  booktitle={OpenMP: Heterogenous Execution and Data Movements: 11th International Workshop on OpenMP, IWOMP 2015, Aachen, Germany, October 1-2, 2015, Proceedings 11},
  pages={45--59},
  year={2015},
  organization={Springer International Publishing}
}

@inproceedings{pirkelbauer2011runtime,
  title={Runtime detection of c-style errors in upc code},
  author={Pirkelbauer, Peter and Liao, Chunhua and Panas, Thomas and Quinlan, Dan},
  booktitle={Proceedings of fifth conference on partitioned global address space programming models, PGAS},
  volume={11},
  year={2011}
}

@inproceedings{lidman2014automated,
  title={An automated performance-aware approach to reliability transformations},
  author={Lidman, Jacob and McKee, Sally A and Quinlan, Daniel J and Liao, Chunhua},
  booktitle={Euro-Par 2014: Parallel Processing Workshops: Euro-Par 2014 International Workshops, Porto, Portugal, August 25-26, 2014, Revised Selected Papers, Part I 20},
  pages={523--534},
  year={2014},
  organization={Springer International Publishing}
}

@inproceedings{liao2007compile,
  title={A compile-time cost model for OpenMP},
  author={Liao, Chunhua and Chapman, Barbara},
  booktitle={2007 IEEE international parallel and distributed processing symposium},
  pages={1--8},
  year={2007},
  organization={IEEE}
}

@inproceedings{liao2010rose,
  title={A ROSE-based OpenMP 3.0 research compiler supporting multiple runtime libraries},
  author={Liao, Chunhua and Quinlan, Daniel J and Panas, Thomas and De Supinski, Bronis R},
  booktitle={Beyond Loop Level Parallelism in OpenMP: Accelerators, Tasking and More: 6th Internationan Workshop on OpenMP, IWOMP 2010, Tsukuba, Japan, June 14-16, 2010 Proceedings 6},
  pages={15--28},
  year={2010},
  organization={Springer Berlin Heidelberg}
}

@inproceedings{ma2012openmp,
  title={An OpenMP analyzer for detecting concurrency errors},
  author={Ma, Hongyi and Chen, Qichang and Wang, Liqiang and Liao, Chunhua and Quinlan, Daniel},
  booktitle={2012 41st International Conference on Parallel Processing Workshops},
  pages={590--591},
  year={2012},
  organization={IEEE}
}

@inproceedings{liao2013early,
  title={Early experiences with the OpenMP accelerator model},
  author={Liao, Chunhua and Yan, Yonghong and De Supinski, Bronis R and Quinlan, Daniel J and Chapman, Barbara},
  booktitle={OpenMP in the Era of Low Power Devices and Accelerators: 9th International Workshop on OpenMP, IWOMP 2013, Canberra, ACT, Australia, September 16-18, 2013. Proceedings 9},
  pages={84--98},
  year={2013},
  organization={Springer Berlin Heidelberg}
}

@inproceedings{yan2015supporting,
  title={Supporting multiple accelerators in high-level programming models},
  author={Yan, Yonghong and Lin, Pei-Hung and Liao, Chunhua and de Supinski, Bronis R and Quinlan, Daniel J},
  booktitle={Proceedings of the Sixth International Workshop on Programming Models and Applications for Multicores and Manycores},
  pages={170--180},
  year={2015}
}

@incollection{vanderbruggen2017directive,
  title={Directive-based tile abstraction to distribute loops on accelerators},
  author={Vanderbruggen, Tristan and Cavazos, John and Liao, Chunhua and Quinlan, Daniel},
  booktitle={Proceedings of the General Purpose GPUs},
  pages={53--62},
  year={2017}
}

@inproceedings{liao2010effective,
  title={Effective source-to-source outlining to support whole program empirical optimization},
  author={Liao, Chunhua and Quinlan, Daniel J and Vuduc, Richard and Panas, Thomas},
  booktitle={Languages and Compilers for Parallel Computing: 22nd International Workshop, LCPC 2009, Newark, DE, USA, October 8-10, 2009, Revised Selected Papers 22},
  pages={308--322},
  year={2010},
  organization={Springer Berlin Heidelberg}
}

@inproceedings{liao2009extending,
  title={Extending automatic parallelization to optimize high-level abstractions for multicore},
  author={Liao, Chunhua and Quinlan, Daniel J and Willcock, Jeremiah J and Panas, Thomas},
  booktitle={Evolving OpenMP in an Age of Extreme Parallelism: 5th International Workshop on OpenMP, IWOMP 2009 Dresden, Germany, June 3-5, 2009 Proceedings 5},
  pages={28--41},
  year={2009},
  organization={Springer Berlin Heidelberg}
}

@inproceedings{lidman2012rose,
  title={Rose:: Fttransform-a source-to-source translation framework for exascale fault-tolerance research},
  author={Lidman, Jacob and Quinlan, Daniel J and Liao, Chunhua and McKee, Sally A},
  booktitle={IEEE/IFIP International Conference on Dependable Systems and Networks Workshops (DSN 2012)},
  pages={1--6},
  year={2012},
  organization={IEEE}
}

@inproceedings{ma2013symbolic,
  title={Symbolic analysis of concurrency errors in OpenMP programs},
  author={Ma, Hongyi and Diersen, Steve R and Wang, Liqiang and Liao, Chunhua and Quinlan, Daniel and Yang, Zijiang},
  booktitle={2013 42nd International Conference on Parallel Processing},
  pages={510--516},
  year={2013},
  organization={IEEE}
}

@inproceedings{huang2006implementation,
  title={An implementation and evaluation of thread subteam for openmp extensions},
  author={Huang, Lei and Chapman, Barbara and Liao, Chunhua},
  booktitle={Workshop on Programming Models for Ubiquitous Parallelism (PMUP 2006), Seattle, WA},
  year={2006}
}

@inproceedings{hernandez2005dragon,
  title={Dragon: A static and dynamic tool for OpenMP},
  author={Hernandez, Oscar and Liao, Chunhua and Chapman, Barbara},
  booktitle={Shared Memory Parallel Programming with Open MP: 5th International Workshop on Open MP Applications and Tools, WOMPAT 2004, Houston, TX, USA, May 17-18, 2004, Revised Selected Papers 5},
  pages={53--66},
  year={2005},
  organization={Springer Berlin Heidelberg}
}

@inproceedings{quinlan2011rose,
  title={The ROSE source-to-source compiler infrastructure},
  author={Quinlan, Dan and Liao, Chunhua},
  booktitle={Cetus users and compiler infrastructure workshop, in conjunction with PACT},
  volume={2011},
  pages={1},
  year={2011},
  organization={Citeseer}
}

@inproceedings{hernandez2006tool,
  title={A tool to display array access patterns in OpenMP programs},
  author={Hernandez, Oscar R and Liao, Chunhua and Chapman, Barbara M},
  booktitle={Applied Parallel Computing. State of the Art in Scientific Computing: 7th International Workshop, PARA 2004, Lyngby, Denmark, June 20-23, 2004. Revised Selected Papers 7},
  pages={490--498},
  year={2006},
  organization={Springer Berlin Heidelberg}
}

@inproceedings{zhao2018bridging,
  title={Bridging the gap between deep learning and sparse matrix format selection},
  author={Zhao, Yue and Li, Jiajia and Liao, Chunhua and Shen, Xipeng},
  booktitle={Proceedings of the 23rd ACM SIGPLAN symposium on principles and practice of parallel programming},
  pages={94--108},
  year={2018}
}

@inproceedings{royuela2012auto,
  title={Auto-scoping for OpenMP tasks},
  author={Royuela, Sara and Duran, Alejandro and Liao, Chunhua and Quinlan, Daniel J},
  booktitle={OpenMP in a Heterogeneous World: 8th International Workshop on OpenMP, IWOMP 2012, Rome, Italy, June 11-13, 2012. Proceedings 8},
  pages={29--43},
  year={2012},
  organization={Springer Berlin Heidelberg}
}

@inproceedings{zhao2016towards,
  title={Towards ontology-based program analysis},
  author={Zhao, Yue and Chen, Guoyang and Liao, Chunhua and Shen, Xipeng},
  booktitle={30th European Conference on Object-Oriented Programming (ECOOP 2016)},
  year={2016},
  organization={Schloss Dagstuhl-Leibniz-Zentrum fuer Informatik}
}

@inproceedings{liao2015enhancing,
  title={Enhancing domain specific language implementations through ontology},
  author={Liao, Chunhua and Lin, Pei-Hung and Quinlan, Daniel J and Zhao, Yue and Shen, Xipeng},
  booktitle={Proceedings of the 5th International Workshop on Domain-Specific Languages and High-Level Frameworks for High Performance Computing},
  pages={1--9},
  year={2015}
}

@inproceedings{liao2018semantics,
  title={A semantics-driven approach to improving DataRaceBench’s OpenMP standard coverage},
  author={Liao, Chunhua and Lin, Pei-Hung and Schordan, Markus and Karlin, Ian},
  booktitle={Evolving OpenMP for Evolving Architectures: 14th International Workshop on OpenMP, IWOMP 2018, Barcelona, Spain, September 26--28, 2018, Proceedings 14},
  pages={189--202},
  year={2018},
  organization={Springer International Publishing}
}

@article{liao2007openuh,
  title={OpenUH: An optimizing, portable OpenMP compiler},
  author={Liao, Chunhua and Hernandez, Oscar and Chapman, Barbara and Chen, Wenguang and Zheng, Weimin},
  journal={Concurrency and Computation: Practice and Experience},
  volume={19},
  number={18},
  pages={2317--2332},
  year={2007},
  publisher={Wiley Online Library}
}

@techreport{bari2018data,
  title={Is data placement optimization still relevant on newer GPUs?},
  author={Bari, M and Stoltzfus, Larisa and Lin, P and Liao, Chunhua and Emani, Murali and Chapman, Barbara},
  year={2018},
  institution={Lawrence Livermore National Lab.(LLNL), Livermore, CA (United States)}
}

@inproceedings{rahman2012studying,
  title={Studying the impact of application-level optimizations on the power consumption of multi-core architectures},
  author={Rahman, Shah Mohammad Faizur and Guo, Jichi and Bhat, Akshatha and Garcia, Carlos and Sujon, Majedul Haque and Yi, Qing and Liao, Chunhua and Quinlan, Daniel},
  booktitle={Proceedings of the 9th Conference on Computing Frontiers},
  pages={123--132},
  year={2012}
}

@article{liao2008automatic,
  title={Automatic parallelization using OpenMP based on STL semantics},
  author={Liao, Chunhua and Quinlan, Daniel J and Willcock, Jeremiah J and Panas, Thomas},
  journal={Languages and compilers for parallel computing (LCPC)},
  year={2008}
}

@article{mishra2019data,
  title={Data reuse analysis for gpu offloading using openmp},
  author={Mishra, Alok and Liao, Chunhua and Chapman, Barbara},
  journal={J. Supercomput},
  volume={100},
  year={2019}
}

@inproceedings{ren2019opera,
  title={Opera: Similarity Analysis on Data Access Patterns of OpenMP Tasks to Optimize Task Affinity},
  author={Ren, Jie and Liao, Chunhua and Li, Dong},
  booktitle={2019 IEEE International Parallel and Distributed Processing Symposium Workshops (IPDPSW)},
  pages={382--386},
  year={2019},
  organization={IEEE}
}

@inproceedings{lin2019exploring,
  title={Exploring regression of data race detection tools using dataracebench},
  author={Lin, Pei-Hung and Liao, Chunhua and Schordan, Markus and Karlin, Ian},
  booktitle={2019 IEEE/ACM 3rd International Workshop on Software Correctness for HPC Applications (Correctness)},
  pages={11--18},
  year={2019},
  organization={IEEE}
}

@inproceedings{xu2019machine,
  title={Machine learning guided optimal use of GPU unified memory},
  author={Xu, Hailu and Emani, Murali and Lin, Pei-Hung and Hu, Liting and Liao, Chunhua},
  booktitle={2019 IEEE/ACM Workshop on Memory Centric High Performance Computing (MCHPC)},
  pages={64--70},
  year={2019},
  organization={IEEE}
}

@inproceedings{yan2019extending,
  title={Extending openmp metadirective semantics for runtime adaptation},
  author={Yan, Yonghong and Wang, Anjia and Liao, Chunhua and Scogland, Thomas RW and de Supinski, Bronis R},
  booktitle={OpenMP: Conquering the Full Hardware Spectrum: 15th International Workshop on OpenMP, IWOMP 2019, Auckland, New Zealand, September 11--13, 2019, Proceedings 15},
  pages={201--214},
  year={2019},
  organization={Springer International Publishing}
}

@inproceedings{ye2018using,
  title={Using polyhedral analysis to verify openmp applications are data race free},
  author={Ye, Fangke and Schordan, Markus and Liao, Chunhua and Lin, Pei-Hung and Karlin, Ian and Sarkar, Vivek},
  booktitle={2018 IEEE/ACM 2nd International Workshop on Software Correctness for HPC Applications (Correctness)},
  pages={42--50},
  year={2018},
  organization={IEEE}
}

@inproceedings{wang2019ompparser,
  title={Ompparser: A standalone and unified OpenMP parser},
  author={Wang, Anjia and Shi, Yaying and Yi, Xinyao and Yan, Yonghong and Liao, Chunhua and de Supinski, Bronis R},
  booktitle={OpenMP: Conquering the Full Hardware Spectrum: 15th International Workshop on OpenMP, IWOMP 2019, Auckland, New Zealand, September 11--13, 2019, Proceedings 15},
  pages={140--152},
  year={2019},
  organization={Springer International Publishing}
}

@inproceedings{mendoncca2020autoparbench,
  title={AutoParBench: a unified test framework for OpenMP-based parallelizers},
  author={Mendon{\c{c}}a, Gleison Souza Diniz and Liao, Chunhua and Pereira, Fernando Magno Quint{\~a}o},
  booktitle={Proceedings of the 34th ACM International Conference on Supercomputing},
  pages={1--10},
  year={2020}
}

@inproceedings{pirkelbauer2020xplacer,
  title={Xplacer: Automatic analysis of data access patterns on heterogeneous cpu/gpu systems},
  author={Pirkelbauer, Peter and Lin, Pei-Hung and Vanderbruggen, Tristan and Liao, Chunhua},
  booktitle={2020 IEEE International Parallel and Distributed Processing Symposium (IPDPS)},
  pages={997--1007},
  year={2020},
  organization={IEEE}
}

@inproceedings{gosselin2020extending,
  title={Extending FreeCompilerCamp. org as an Online Self-Learning Platform for Compiler Development},
  author={Gosselin, Justin and Wang, Anjia and Pirkelbauer, Peter and Liao, Chunhua and Yan, Yonghong and Dechev, Damian},
  booktitle={2020 IEEE/ACM Workshop on Education for High-Performance Computing (EduHPC)},
  pages={43--52},
  year={2020},
  organization={IEEE}
}

@inproceedings{verma2020enhancing,
  title={Enhancing dataracebench for evaluating data race detection tools},
  author={Verma, Gaurav and Shi, Yaying and Liao, Chunhua and Chapman, Barbara and Yan, Yonghong},
  booktitle={2020 IEEE/ACM 4th International Workshop on Software Correctness for HPC Applications (Correctness)},
  pages={20--30},
  year={2020},
  organization={IEEE}
}

@inproceedings{nan2021deep,
  title={Deep nlp-based co-evolvement for synthesizing code analysis from natural language},
  author={Nan, Zifan and Guan, Hui and Shen, Xipeng and Liao, Chunhua},
  booktitle={Proceedings of the 30th ACM SIGPLAN International Conference on Compiler Construction},
  pages={141--152},
  year={2021}
}

@inproceedings{yi2021cudamicrobench,
  title={CUDAMicroBench: Microbenchmarks to Assist CUDA Performance Programming},
  author={Yi, Xinyao and Stokes, David and Yan, Yonghong and Liao, Chunhua},
  booktitle={2021 IEEE International Parallel and Distributed Processing Symposium Workshops (IPDPSW)},
  pages={397--406},
  year={2021},
  organization={IEEE}
}

@inproceedings{liao2021hpc,
  title={Hpc ontology: Towards a unified ontology for managing training datasets and ai models for high-performance computing},
  author={Liao, Chunhua and Lin, Pei-Hung and Verma, Gaurav and Vanderbruggen, Tristan and Emani, Murali and Nan, Zifan and Shen, Xipeng},
  booktitle={2021 IEEE/ACM Workshop on Machine Learning in High Performance Computing Environments (MLHPC)},
  pages={69--80},
  year={2021},
  organization={IEEE}
}

@inproceedings{verma2021hpcfair,
  title={Hpcfair: Enabling fair ai for hpc applications},
  author={Verma, Gaurav and Emani, Murali and Liao, Chunhua and Lin, Pei-Hung and Vanderbruggen, Tristan and Shen, Xipeng and Chapman, Barbara},
  booktitle={2021 IEEE/ACM Workshop on Machine Learning in High Performance Computing Environments (MLHPC)},
  pages={58--68},
  year={2021},
  organization={IEEE}
}

@inproceedings{shi2021rds,
  title={RDS: a cloud-based metaservice for detecting data races in parallel programs},
  author={Shi, Yaying and Wang, Anjia and Yan, Yonghong and Liao, Chunhua},
  booktitle={Proceedings of the 14th IEEE/ACM International Conference on Utility and Cloud Computing},
  pages={1--10},
  year={2021}
}

@inproceedings{lin2021high,
  title={High-precision evaluation of both static and dynamic tools using dataracebench},
  author={Lin, Pei-Hung and Liao, Chunhua},
  booktitle={2021 IEEE/ACM 5th International Workshop on Software Correctness for HPC Applications (Correctness)},
  pages={1--8},
  year={2021},
  organization={IEEE}
}

@article{xu2022xunified,
  title={XUnified: A Framework for Guiding Optimal Use of GPU Unified Memory},
  author={Xu, Hailu and Lin, Pei-Hung and Emani, Murali and Hu, Liting and Liao, Chunhua},
  journal={IEEE Access},
  volume={10},
  pages={82614--82625},
  year={2022},
  publisher={IEEE}
}

@inproceedings{nesterenko2022modeling,
  title={Modeling optimization of stencil computations via domain-level properties},
  author={Nesterenko, Brandon and Yi, Qing and Lin, Pei-Hung and Liao, Chunhua and Runnels, Brandon},
  booktitle={Proceedings of the Thirteenth International Workshop on Programming Models and Applications for Multicores and Manycores},
  pages={35--44},
  year={2022}
}

@inproceedings{liao2021extending,
  title={Extending OpenMP for machine learning-driven adaptation},
  author={Liao, Chunhua and Wang, Anjia and Georgakoudis, Giorgis and de Supinski, Bronis R and Yan, Yonghong and Beckingsale, David and Gamblin, Todd},
  booktitle={International Workshop on Accelerator Programming Using Directives},
  pages={49--69},
  year={2021},
  organization={Springer International Publishing Cham}
}

@inproceedings{flynn2022finding,
  title={Finding reusable machine learning components to build programming language processing pipelines},
  author={Flynn, Patrick and Vanderbruggen, Tristan and Liao, Chunhua and Lin, Pei-Hung and Emani, Murali and Shen, Xipeng},
  booktitle={European Conference on Software Architecture},
  pages={402--417},
  year={2022},
  organization={Springer International Publishing Cham}
}

@inproceedings{georgakoudis2022extending,
  title={Extending OpenMP to Support Automated Function Specialization Across Translation Units},
  author={Georgakoudis, Giorgis and Scogland, Thomas RW and Liao, Chunhua and de Supinski, Bronis R},
  booktitle={International Workshop on OpenMP},
  pages={159--173},
  year={2022},
  organization={Springer International Publishing Cham}
}

@inproceedings{lin2022making,
  title={Making Machine Learning Datasets and Models FAIR for HPC: A Methodology and Case Study},
  author={Lin, Pei-Hung and Liao, Chunhua and Chen, Winson and Vanderbruggen, Tristan and Emani, Murali and Xu, Hailu},
  booktitle={2022 Fourth International Conference on Transdisciplinary AI (TransAI)},
  pages={128--134},
  year={2022},
  organization={IEEE}
}

@inproceedings{dorta2022generating,
  title={Generating and Analyzing Program Call Graphs using Ontology},
  author={Dorta, Ethan and Yan, Yonghong and Liao, Chunhua},
  booktitle={2022 IEEE/ACM Workshop on Programming and Performance Visualization Tools (ProTools)},
  pages={11--20},
  year={2022},
  organization={IEEE}
}

@inproceedings{nan2022interactive,
  title={Interactive NLU-Powered Ontology-Based Workflow Synthesis for FAIR Support of HPC},
  author={Nan, Zifan and Dave, Mithil and Shen, Xipeng and Liao, Chunhua and Vanderbruggen, Tristan and Lin, Pei-Hung and Emani, Murali},
  booktitle={2022 IEEE/ACM International Workshop on HPC User Support Tools (HUST)},
  pages={29--40},
  year={2022},
  organization={IEEE}
}

@inproceedings{chen2022early,
  title={Early experience with transformer-based similarity analysis for DataRaceBench},
  author={Chen, Winson and Vanderbruggen, Tristan and Lin, Pei-Hung and Liao, Chunhua and Emani, Murali},
  booktitle={2022 IEEE/ACM Sixth International Workshop on Software Correctness for HPC Applications (Correctness)},
  pages={45--53},
  year={2022},
  organization={IEEE}
}

@article{magalhaes2022automatic,
  title={Automatic inspection of program state in an uncooperative environment},
  author={Magalh{\~a}es, Jos{\'e} Wesley de Souza and Liao, Chunhua and Pereira, Fernando Magno Quint{\~a}o},
  journal={Software: Practice and Experience},
  volume={52},
  number={12},
  pages={2727--2758},
  year={2022}
}

@article{hernandez2006minisymposia,
  title={Minisymposia-VI Distributed Computing: Tools, Paradigms and Infrastructures-A Tool to Display Array Access Patterns in OpenMP Programs},
  author={Hernandez, Oscar R and Liao, Chunhua and Chapman, Barbara M},
  journal={Lecture Notes in Computer Science},
  volume={3732},
  pages={490--498},
  year={2006},
  publisher={Berlin: Springer-Verlag, 1973-}
}

@inproceedings{chen2023lm4hpc,
  title={Lm4hpc: Towards effective language model application in high-performance computing},
  author={Chen, Le and Lin, Pei-Hung and Vanderbruggen, Tristan and Liao, Chunhua and Emani, Murali and De Supinski, Bronis},
  booktitle={International Workshop on OpenMP},
  pages={18--33},
  year={2023},
  organization={Springer Nature Switzerland Cham}
}

@inproceedings{lei2023creating,
  title={Creating a Dataset for High-Performance Computing Code Translation using LLMs: A Bridge Between OpenMP Fortran and C++},
  author={Lei, Bin and Ding, Caiwen and Chen, Le and Lin, Pei-Hung and Liao, Chunhua},
  booktitle={2023 IEEE High Performance Extreme Computing Conference (HPEC)},
  pages={1--7},
  year={2023},
  organization={IEEE}
}

@inproceedings{yan2019cloud,
  title={Cloud-based Collaborative Development Environments for Research Software Tools and Applications},
  author={Yan, Yonghong and Liao, Chunhua},
  booktitle={Workshop on Best Practices and Tools for Computational and DataIntensive Research},
  year={2019}
}

@inproceedings{ding2023hpc,
  title={Hpc-gpt: Integrating large language model for high-performance computing},
  author={Ding, Xianzhong and Chen, Le and Emani, Murali and Liao, Chunhua and Lin, Pei-Hung and Vanderbruggen, Tristan and Xie, Zhen and Cerpa, Alberto and Du, Wan},
  booktitle={Proceedings of the SC'23 Workshops of The International Conference on High Performance Computing, Network, Storage, and Analysis},
  pages={951--960},
  year={2023}
}

@inproceedings{chen2023data,
  title={Data race detection using large language models},
  author={Chen, Le and Ding, Xianzhong and Emani, Murali and Vanderbruggen, Tristan and Lin, Pei-Hung and Liao, Chunhua},
  booktitle={Proceedings of the SC'23 Workshops of The International Conference on High Performance Computing, Network, Storage, and Analysis},
  pages={215--223},
  year={2023}
}

@inproceedings{murtovi2024enhancing,
  title={Enhancing Performance Through Control-Flow Unmerging and Loop Unrolling on GPUs},
  author={Murtovi, Alnis and Georgakoudis, Giorgis and Parasyris, Konstantinos and Liao, Chunhua and Laguna, Ignacio and Steffen, Bernhard},
  booktitle={2024 IEEE/ACM International Symposium on Code Generation and Optimization (CGO)},
  pages={106--118},
  year={2024},
  organization={IEEE}
}

@inproceedings{yi2024developing,
  title={Developing an Interactive OpenMP Programming Book with Large Language Models},
  author={Yi, Xinyao and Wang, Anjia and Yan, Yonghong and Liao, Chunhua},
  booktitle={International Workshop on OpenMP},
  pages={176--194},
  year={2024},
  organization={Springer Nature Switzerland Cham}
}

@inproceedings{sekender2024finding,
  title={Finding Equivalent OpenMP Fortran and C/C++ Code Snippets Using Large Language Models},
  author={Sekender, Naveed and Lin, Pei-Hung and Liao, Chunhua},
  booktitle={International Workshop on OpenMP},
  pages={143--160},
  year={2024},
  organization={Springer Nature Switzerland Cham}
}

@article{pirkelbauer2024supporting,
  title={Supporting Ada in the ROSE compiler},
  author={Pirkelbauer, Peter and Liao, Chunhua and Lin, Pei-Hung and Wright, David and Reynolds, Charles and Quinlan, Daniel},
  journal={ACM SIGAda Ada Letters},
  volume={44},
  number={1},
  pages={100--106},
  year={2024},
  publisher={ACM New York, NY, USA}
}

```