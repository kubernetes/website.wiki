## Repo maintenance and upkeep

This page describes how the docs team maintains this repository. It contains information that affects repo health but doesn't directly affect the [contributor experience](https://kubernetes.io/editdocs/).

### Redirects

- **5 spaces for redirects:** When adding entries to the [`_redirects`](https://github.com/kubernetes/kubernetes.github.io/blob/master/_redirects) file, separate source URLs, target URLs, and redirect types by 5 spaces. For example:
```
/docs/admin/     /docs/concepts/cluster-administration/cluster-administration-overview/     301
```
