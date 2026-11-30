# Halos Data Science

NVIDIA Halos Data Science provides statistical workflows for evaluating autonomous driving policies, focused on combining diverse sources of validation evidence into high precision performance estimates.

## Motivation

Real-world testing remains the gold standard for validating an autonomous driving policy, providing direct observations of how a system will perform when deployed at scale. However, this is not the only source of validation evidence. Tests in simulation, tests of previous policy versions, and tests in different but related deployment regions can all provide some signals about a policy's performance, but on their own, these measurements can be biased, due to a domain gap.

NVIDIA Halos Data Science provides developers tools to unlock the value of these auxiliary data source for safety validation, helping developers obtain more precise performance estimates with the same testing budge.

## Getting Started

To get started, visit the repositories linked below for the specific statistical tools and workflows. This page will be updated with new tools as they are released.

### [X4Val](https://github.com/NVlabs/x4val)

Leveraging auxiliary validation data sources for high precision estimates of population-level statistics. Visit the [X4Val GitHub page](https://github.com/NVlabs/x4val) to get started.

## Support

- **Code bugs, documentation issues, and feature requests:** use the appropriate template in the [GitHub issue chooser](https://github.com/NVlabs/halos-data-science/issues/new/choose).
- **Security vulnerabilities:** follow [SECURITY.md](SECURITY.md) to report them privately to NVIDIA. Do not report vulnerabilities in public issues, discussions, or pull requests.

## License

See [LICENSE](LICENSE) for the terms governing use of this project.
