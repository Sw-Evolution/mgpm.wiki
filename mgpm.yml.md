```yaml
github:
  token: abcdef0123456789...

repositories:
  -
    # generic git repository
    type: git
    name: acme
    url: http://example.com/acme.git

  -
    # github provider
    type: github
    owner: acme
    name: 'foo|bar' # regexp pattern

  -
    # gitlab provider
    type: gitlab
    url: http://example.com/
    token: abcdef0123456789...
    namespace: acme
    project: 'foo|bar' # (optional) name of projects, regexp pattern are allowed
    archived: true # (optional) include archived projects, default is false
```