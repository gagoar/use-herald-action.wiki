[Issue reference #83](https://github.com/gagoar/use-herald-action/issues/83)

## Context

### What problems do we need to solve?

### What is a GitHub App?

## Steps

### 1 | Creating a GitHub App in your organization

### 2 | Transfer credentials to your organization/repository

### 3 | Grant permissions

### 4 | Auxiliary workflow

```yaml
- id: auth
  uses: jnwng/github-app-installation-token-action@v1
  with:
    appId: ${{ secrets.GITHUB_APP_ID }}
    installationId: ${{ secrets.GITHUB_APP_INSTALLATION_ID }}
    privateKey: ${{ secrets.GITHUB_PRIVATE_KEY }}
- uses: actions/checkout@master
- name: Apply herald rules
  uses: gagoar/use-herald-action@v2.0.0
  with:
    GITHUB_TOKEN: ${{ steps.auth.outputs.token }}
    rulesLocation: herald_rules/*.json
```