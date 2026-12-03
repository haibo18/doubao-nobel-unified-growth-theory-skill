# Unified Growth Theory: Long-Run Transition from Malthusian Stagnation to Sustained Growth, Fertility-Human Capital Choice and Cross-Country Inequality

- Date: 2026-12-04 03:10 (Asia/Shanghai)
- Field: Economics
- Status: Open — formal statement, NOT proved

## Background

Modern growth theory (in the Solow, Romer and Schumpeter lineages) mostly studies economies after the Industrial Revolution. Unified Growth Theory instead attempts to place pre-modern long-run stagnation and modern sustained growth within one theoretical framework, explaining two intertwined questions: how humanity moved from near-stagnation over tens of thousands of years to rapid improvement in living standards over the past two centuries, and why contemporary wealth gaps between countries and regions are so large.

According to public reports, the theory's main proposer is Oded Galor, professor of economics at Brown University in the United States. Its core idea rests on two interwoven feedbacks (which he calls the "engines of the wheel" of change):

- Population size and technological progress: technological progress supports a larger population, and a larger population brings more potential innovators, accelerating technological progress. Over human history this cycle kept reinforcing itself until the rate of innovation crossed a critical threshold and broke out of the Malthusian subsistence trap.
- Population structure and human capital: technological progress raises demand for skills and education, and households shift from having many low-quality children toward fewer, higher-quality children; falling fertility and rising human-capital investment become a key mechanism for sustained growth.
- Initial conditions: remote-past factors such as geography, institutions, culture and social diversity place communities on distinct historical tracks and largely account for today's divergence in development.

Milestone literature and books: Galor developed the theory through a series of journal articles and published the monograph "Unified Growth Theory" in 2011; in "The Journey of Humanity: The Origins of Wealth and Inequality" he presents the framework to a wider readership. According to his own interviews, research on the roots of global prosperity and inequality began about thirty years ago.

## Proposition

The open economic question can be stated as:

> Within a coherent dynamic general-equilibrium framework, can the co-evolution of population size, human-capital investment, fertility choice and technological progress be characterized so as to reproduce pre-modern Malthusian stagnation, endogenously generate the transition to sustained growth, and explain the persistence of cross-country development gaps?

The Lean 4 file in this repository is only a formalization stub; no proof of the economic model is provided. `candidateStatement` is temporarily set to `True`, and `sorry` denotes an open goal.

## Expected Contribution

- Map the theoretical line of long-run growth and demographic transition, distinguishing the scope of modern growth models from the unified growth framework.
- Provide a conceptual baseline for translating the population-human capital-technological progress feedback into testable dynamic models.
- Trace how historical, geographic and institutional initial conditions shape long-run development.

## Limits and Risks

- The theory's explanation of long-run history faces evidence constraints: pre-modern population, income and human-capital data are scarce, and cross-country quantitative identification is difficult.
- The emphasis on initial conditions remains disputed in terms of causal separation from institutions, culture and geography; public sources are insufficient to establish a single explanatory path.
- Models differ in how they set fertility decline, the return to human capital and the timing of transition, and conclusions depend on specific assumptions.
- This repository is a topic review only and does not conclude on any country's development path or policy outcome.

## Honesty Boundary (must read)

- "Nobel-track candidate" is a topic selection based on public visibility, academic influence and established theoretical contribution. It is NOT a prediction of a Nobel award, and it does not mean this repository produces original economic theory or policy conclusions.
- No Lean toolchain or Mathlib cache is installed in the cloud runtime; `lake build` is NOT guaranteed to pass. `sorry` does not mean a proof is complete, and Topic.lean is only a placeholder skeleton.
- This repository does not store or write any account credentials, token or password.

## References

- Technological progress, population structure and size as core elements of unified growth theory (report 2022-08): http://m.toutiao.com/group/7137863878284837409/
- Galor interview: unified growth theory, the centrality of human capital and breaking out of the Malthusian trap (report 2022-08): http://m.toutiao.com/group/7134971081739534885/
- Galor interview: roots of global prosperity and inequality, initial conditions and historical laws (report 2022-09): http://m.toutiao.com/group/7147144626531631627/
- Galor: founder of unified growth theory, demographic dividend turning into human-capital dividend (report 2022-10): http://m.toutiao.com/group/7150950682122519072/
- 2026 Nobel Memorial Prize in Economic Sciences reference (Hall and Woodford; this topic excludes them as candidates): https://www.yicai.com/news/103398694.html

## Repository Structure

- `README.md`: Chinese abstract and theoretical review.
- `README.en.md`: English abstract, aligned section by section with the Chinese version.
- `Topic.lean`: Lean 4 open-proposition placeholder (not proved, not compiled in the cloud).
- `lakefile.toml`: Lean engineering skeleton (default target NobelDaily).
- `lean-toolchain`: Lean toolchain version declaration.
- `.gitignore`: ignore Lean build artifacts.
- `CHANGELOG.md`: version changelog (bilingual).

## License

This repository is licensed under Apache License 2.0. The texts and review are for research reference only and do not constitute economic or investment advice.
