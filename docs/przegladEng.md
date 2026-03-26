In web application development, choosing the right technology is one of the key architectural decisions that directly impact system performance, scalability, and maintenance costs. Among the available solutions, two frameworks stand out: Laravel, based on PHP, and NestJS, based on Node.js. Both represent fundamentally different approaches to architecture and execution.
PHP, the foundation of Laravel, operates on a synchronous model using PHP-FPM processes, where each HTTP request is handled by a separate process or thread. In contrast, Node.js, on which NestJS is built, employs an event-driven model with non-blocking I/O, allowing for the simultaneous handling of multiple connections within a single thread. This fundamental difference suggests that both technologies may exhibit significantly different performance characteristics depending on the specific nature of the load.
A review of available literature reveals several significant research gaps. Previous comparative studies have mainly focused on comparing Laravel with Express.js or other minimalist REST API frameworks. However, few have directly compared Laravel with NestJS—a framework which, unlike Express.js, features architectural complexity and a wealth of features comparable to Laravel. Furthermore, most studies are conducted in heterogeneous environments, making it difficult to generalize results. This paper aims to fill these gaps by directly comparing Laravel and NestJS in a controlled Docker container environment.

Research Objective
The objective of this study is to conduct an experimental comparative analysis of the performance of web applications implemented using Laravel and NestJS. As part of this research, functionally equivalent applications will be developed in both technologies and subjected to performance tests under various load scenarios.

Specific objectives include:
• Comparing application response times under varying loads,
• Analyzing system resource consumption (CPU, memory),
• Evaluating system throughput (requests per second),
• Analyzing the impact of specific technological choices (e.g., ORM, caching) on performance.

Hypotheses / Research Theses
H1: An application implemented in NestJS (Node.js) achieves higher performance under high concurrency conditions than one implemented in Laravel (PHP).
H2: An application implemented in Laravel exhibits more stable response times under low to medium load compared to a NestJS-based implementation.
H3: The choice of data access layer (ORM) has a significant impact on overall application performance, potentially overshadowing the choice of the backend framework itself.

2. Literature Review
2.1. Overview of Laravel and the PHP Ecosystem
Laravel is a mature PHP framework with a rich ecosystem, advanced caching, routing, and middleware, making it a preferred choice for complex enterprise applications [2, 3]. The trade-off for this extensibility is higher resource overhead compared to lighter PHP frameworks. Ahmed et al. [3] demonstrated CodeIgniter's advantage over Laravel in all load scenarios, confirming that Laravel's overhead is most evident during intensive operations—lighter frameworks consistently achieve shorter response times at the cost of a reduced feature set [3, 4]. Simultaneously, Abutaleb et al. [5] showed that Laravel achieves surprisingly good throughput in simple scenarios, while its weaknesses appear during complex operations, confirming that its performance profile is strongly dependent on the workload. Importantly, the use of optimization techniques (e.g., route caching, eager loading) yields significant performance gains, highlighting the framework's high potential for tuning [3]. From the perspective of database systems, Rahman et al. [6] showed that the choice of RDBMS can sometimes have a greater impact on performance than the framework itself, suggesting that proper database selection can effectively mitigate framework-specific differences. Regarding deployment, Dhaniswara et al. [7] demonstrated that FrankenPHP with Laravel Octane offers better responsiveness and higher throughput than traditional PHP-FPM, albeit at the cost of significantly higher memory consumption. Crucially, for relational data collections, neither server architecture yielded improvement—the bottleneck remained the ORM and JSON serialization [7].

2.2. Characteristics of NestJS and the Node.js Ecosystem
Node.js, the foundation of NestJS, implements an event-driven model with non-blocking I/O, allowing a single thread to handle multiple connections simultaneously, thereby eliminating costly context switching [8]. This architecture is widely considered to provide better scalability and resource utilization than classic multithreaded servers, particularly for the C10k problem [8]. Lundar and Grønli [1] confirmed this empirically, showing that an event-driven server (Node.js) achieves significantly lower response times and CPU usage than a multithreaded server (Jetty), and that using WebSockets radically reduces network traffic compared to long-polling. Krishna [9] demonstrated the superiority of Node.js (Express) over Django and Spring Boot in terms of latency, throughput, and memory usage. Production data supports this; PayPal reported significant improvements after migrating from Java to Node.js [9]. While Node.js remains limited in CPU-intensive tasks, worker threads and clustering mitigate this issue [9]. NestJS introduces an opinionated, modular architecture with built-in dependency injection and native TypeScript support, making it optimal for large systems requiring long-term maintenance [10, 11]. Alasmar [12] noted that while NestJS has higher cold-start overhead than Express or Fastify, it achieves the best stability and throughput under heavy load. Arroziqi and Susanty [13] showed that the modular monolith in NestJS improves maintainability and stability, although traditional monoliths may outperform it in read-intensive scenarios. Pratama and Raharja [14] confirmed that containerized environments are the optimal platform for Node.js applications.

2.3. Object-Relational Mapping (ORM) and the Data Layer
The ORM layer has a critical impact on performance. Halimi [15] demonstrated that Eloquent in Laravel exhibits significantly higher overhead for complex queries with multiple joins, being approximately 10× slower than raw SQL for queries involving four joins. In the Node.js ecosystem, Zhadko-Bazilevych [16] compared Sequelize, Prisma, and TypeORM, showing that no single ORM dominates all scenarios: Sequelize excels in simple queries, Prisma scales better under parallel load, and TypeORM offers comprehensive support for hierarchical structures. These studies indicate that the choice of ORM and SQL generation strategy can impact performance as much as the choice of the framework itself.

2.4. Existing Comparative Studies of Web Frameworks
Comparative studies indicate that Node.js typically achieves higher performance in I/O-intensive scenarios, while PHP remains competitive in database operations and synchronous tasks [18, 19, 20]. Lei et al. [18] and Odeniran et al. [19] showed a consistent advantage for Node.js in throughput and latency, which increases with data scale. An exception is the study by Siahaan and Wijaya [17], where Laravel achieved an average response time more than 6 times shorter than that of Express.js when performing large MySQL read queries. This suggests that the synchronous PHP-FPM model can be more efficient than a single-threaded event loop in read-heavy operations. In a direct comparison of five REST API frameworks on Docker, Szewczyk and Skublewska-Paszkowska [21] found Laravel to be the slowest while using the most CPU, whereas Express.js occupied an intermediate position. Zima and Barszcz [11] confirm that ExpressJS is faster under low traffic, while NestJS offers a superior architecture for complex projects. Stępień and Skublewska-Paszkowska [22] demonstrated that while REST in NestJS is more efficient for simple queries, GraphQL provides an advantage for complex relational structures.

2.5. Performance Testing Methodology
The reliability of comparative studies depends on proper tool selection. Khlamov et al. [23] showed that JMeter outperforms Postman under high traffic volumes, offering better scalability and control. Barford and Crovella [24] demonstrated that traditional benchmarks often underestimate real-world server requirements compared to models that mirror actual HTTP traffic statistics. A review by Yenuguli et al. [25] confirms that JMeter is recommended for simulating high production loads due to its mature ecosystem and comprehensive monitoring capabilities.

References
[1] Lundar, J., Grønli, T.-M., Performance Evaluation of a Modern Web Architecture.
[2] Khan, S., Khanam, A. T., Study on MVC Framework for Web Development in PHP.
[3] Ahmed, M. K., Bello, A. H., Jauro, S. S., Dawaki, M., A comparative analysis of performance optimization techniques for benchmarking PHP frameworks: Laravel and Codeigniter.
[4] Niarman, A., Iswandi, Candri, A. K., Comparative Analysis of PHP Frameworks for Development of Academic Information System Using Load and Stress Testing.
[5] Abutaleb, H., Tamimi, A., Alrawashdeh, T., Empirical Study of Most Popular PHP Framework.
[6] Rahman, M. H., Naderuzzaman, M., Kashem, M. A., Salahuddin, B. M., Mahmud, Z., Comparative Study: Performance of MVC Frameworks on RDBMS.
[7] Dhaniswara, A., Kusumasari, T. F., Alam, E. N., Performance Evaluation of Laravel Application Deployment on Docker.
[8] Iyer, G., Node.js: Event Driven Concurrency for Web Applications.
[9] Krishna, V., Scalable and Efficient Backend Development with Node.js: Architecture, Performance, and use Cases.
[10] Munirov, J. J., NestJS vs Express.js: A Comprehensive Comparison.
[11] Zima, B., Barszcz, M., Comparative Analysis of Node.js Frameworks.
[12] Alasmar, I., Evaluating the Performance of the Node.js Frameworks Express, Fastify, and NestJS in Modern Cloud Environments.
[13] Arroziqi, A., Susanty, M., Bridging Monolith and Microservices: A Modular Monolith Architecture for Scalable RESTful Applications Using NestJS.
[14] Pratama, I P. A. E., Raharja, I M. S., Node.js Performance Benchmarking and Analysis at VirtualBox, Docker, and Podman Environment Using Node-Bench Method.
[15] Halimi, H., Comparison of Performance Between Raw SQL and Eloquent ORM in Laravel.
[16] Zhadko-Bazilevych, S., Analysis of ORM Framework Approaches for Node.js.
[17] Siahaan, M., Wijaya, R. W., Performance Comparison Between Laravel and ExpressJs Framework Using Apache JMeter.
[18] Lei, K., Ma, Y., Tan, Z., Performance Comparison and Evaluation of Web Development Technologies in PHP, Python, and Node.js.
[19] Odeniran, Q., Wimmer, H., Rebman, C., Node.js or PHP? Determining the Better Website Server Backend Scripting Language.
[20] Muttemwar, A., Likhar, Y., Bagade, R., Comparative Analysis for Web Development Performance in Node.JS and Python Technologies.
[21] Szewczyk, M., Skublewska-Paszkowska, M., Performance Comparison of Development Frameworks in Selected Environments in REST API Architecture.
[22] Stępień, K., Skublewska-Paszkowska, M., Performance Evaluation of REST and GraphQL API Approaches in Data Retrieval Scenarios Using NestJS.
[23] Khlamov, S., Mendielieva, M., Vovk, O., Deineko, Z., Comparative Analysis of Jmeter and Postman for API-Based Performance Testing.
[24] Barford, P., Crovella, M., Generating Representative Web Workloads for Network and Server Performance Evaluation.
[25] Yenugula, M., Kodam, R., He, D., Performance and Load Testing: Tools and Challenges.