# Earthquake cycles and fault interactions

> **When one fault ruptures, which parts of a neighboring fault move closer to failure?**

I study fault systems in southeastern Korea. My 3D simulations follow the gradual buildup of stress between earthquakes and the sudden changes during a rupture.

I’m especially interested in what a single average over an entire fault might hide. For each simulated earthquake, I map how stress changes along neighboring faults and at different depths.

## Modeling and analysis

| Focus | Approach |
| --- | --- |
| Fault geometry | I build meshes with [Gmsh](https://gmsh.info/) to represent the shape and orientation of faults at depth. |
| Tectonic loading | I use [PyQuake3D](https://github.com/Computational-Geophysics/PyQuake3D) and [Tandem](https://github.com/TEAR-ERC/tandem) to explore how loading conditions affect stress and slip over time. |
| Stress transfer | I use Python to map changes in Coulomb stress and identify where a rupture favors or inhibits slip on nearby faults. |

<details>
<summary>한국어 소개</summary>

**한 단층에서 지진이 일어나면 이웃 단층의 어느 부분이 더 쉽게 미끄러질까요?**

한반도 남동부의 단층을 3차원으로 모델링해 지진과 지진 사이에 응력이 쌓이는 과정과 단층이 파열될 때 주변으로 응력이 전달되는 과정을 연구합니다. 단층 전체의 평균값만으로는 놓치기 쉬운 변화를 살펴보기 위해, 이웃 단층을 따라 위치와 깊이별로 쿨롱 응력 변화를 비교합니다.

</details>
