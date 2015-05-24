```yaml
github:
  token: abcdef0123456789...

repositories:
  -
    type: git
    name: acme
    url: http://example.com/acme.git

  -
    # Host type
    type: github
    owner: acme
    name: 'foo|bar' # regexp pattern

  -
    type: gitlab
    url: http://example.com/
    token: abcdef0123456789...
    namespace: acme
    project: 'foo|bar' # regexp pattern
```