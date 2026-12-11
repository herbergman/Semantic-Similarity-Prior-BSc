# Bachelor Thesis Repository: "Semantic Similarity Priors for Bayesian Graphical Models"

In this bachelor's thesis (Psychology), I explored whether semantic similarity matrices derived from psychological questionnaire items can be used to obtain useful prior inclusion probabilities and partial correlations for Bayesian (Gaussian) graphical models using those questionnaires.

Results showed modest improvements in approximation of posterior parameters from empirical studies compared to a uniform prediction of the target network density (Using Qwen3-Embedding-8B across 14 target networks: BSS = .236, AUC = .769, edge weight correlation = .611, edge weight MAE = .059). When combined with response data, the semantic prior inclusion probabilities provided improved approximation of a pseudo ground-truth network of PTSD symptoms compared to a uniform prior, particularly at lower sample sizes.

to do:
1. Add code for BDMCMC variance extraction
2. Add code for density table
