## Solving an Algorithmic Problem in the Create Library

This pitch is intentionally open-ended, as the project could be taken in several interesting directions. I propose investigating and developing one or more efficient algorithms or data structures for [Create](https://github.com/create-framework/create), my own creative coding framework written in the Mojo programming language.

Create already provides extensive APIs for two-dimensional [rendering](https://create-framework.org/latest/reference/render/) and [geometry](https://create-framework.org/latest/reference/geometry/), which could provide a foundation for investigating advanced algorithmic problems, either by optimising existing functionality or by extending the framework with new capabilities, such as physics simulation or 3D rendering and geometry.

Mojo’s performance-oriented features, such as explicit SIMD vectorisation, compile-time specialisation, and low-level memory control, make it a particularly interesting language for investigating computationally demanding algorithms.

### Preliminary research question

How can advanced algorithms, data structures, and hardware-level optimisation techniques improve the computational efficiency and scalability of real-time geometry, rendering, or physics simulation?

The research question would be refined according to the specific algorithmic problem selected in collaboration with the supervisor (you).

### Potential research directions

- **Optimisation of collision detection for real-time two-dimensional simulations:** Investigating spatial partitioning, generalised collision detection algorithms, and adaptive acceleration structures for large-scale simulations.
- **Numerically robust computational geometry:** Investigating adaptive-precision arithmetic, exact geometric predicates, and SIMD acceleration to balance computational efficiency with mathematical correctness.
- **Continuous collision detection:** Investigating efficient and numerically robust algorithms for detecting collisions between moving, rotating, or geometrically complex objects over continuous time intervals.
- **Real-time physics simulation and constraint solving:** Investigating numerical integration, parallel constraint solving, and position-based dynamics, potentially forming the foundation of a physics module for Create.
- **Adaptive tessellation and analytic vector rendering:** Investigating efficient rendering algorithms for curved geometry that balance computational cost with visual accuracy.
- **Algorithms for 3D rendering and geometry:** Investigating a specific algorithmic problem within 3D rendering or geometry, such as SIMD-accelerated ray tracing, spatial acceleration structures, software rasterisation, or mesh simplification, potentially forming the foundation of a 3D module for Create.

These directions are intended as alternative research opportunities rather than components of a single project, and I also open for other ideas. The specific problem would be selected based on its academic relevance, difficulty, potential for meaningful contributions, and your research interests.

### Implementation and evaluation

The project would involve reviewing existing literature within the selected research area, analysing established algorithms and their limitations, and investigating potential improvements or alternative approaches.

The resulting algorithms would be implemented in Mojo, leveraging its performance-oriented features where appropriate, and integrated into Create to demonstrate their practical applicability.

The implementations would be evaluated through theoretical analysis and systematic benchmarking against established approaches, considering relevant metrics such as computational complexity, execution time, memory consumption, numerical accuracy, stability, and scalability.

The aim is not merely to implement established algorithms, but to investigate meaningful algorithmic trade-offs and identify opportunities for improvement within the context of creative coding.
