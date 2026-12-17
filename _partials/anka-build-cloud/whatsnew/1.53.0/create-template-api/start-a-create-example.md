```shell
curl -sS -X POST "http://anka.controller:8090/api/v1/vm/create" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "27.2.1-26B131",
    "macos_version": "latest",
    "tag": "vanilla",
    "node_id": "f8707005-4630-4c9c-8403-c9c5964097f6",
    "vcpu": 4,
    "vram": 8192,
    "disk": {"size": "128G"},
    "network_mode": "shared",
    "network_local": "forceon",
    "drain_node": true
  }'
```

```json
{"status":"OK","message":"","body":{"request_id":"2230cf19-698d-4ba6-99aa-6dd13bf37889"}}
```

An IPSW create sends `installer_url` instead of `macos_version`:

```shell
curl -sS -X POST "http://anka.controller:8090/api/v1/vm/create" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "macos-from-ipsw",
    "installer_url": "https://example.com/UniversalMac.ipsw",
    "tag": "vanilla",
    "group_id": "2f0e1c0a-1111-2222-3333-444455556666"
  }'
```
