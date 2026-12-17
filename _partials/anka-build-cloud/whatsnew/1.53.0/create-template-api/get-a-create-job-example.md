```shell
curl -sS "http://anka.controller:8090/api/v1/vm/create?id=2230cf19-698d-4ba6-99aa-6dd13bf37889"
```

```json
{
  "status": "OK",
  "message": "",
  "body": {
    "id": "2230cf19-698d-4ba6-99aa-6dd13bf37889",
    "status": "creating",
    "progress": 0.03,
    "progress_known": true,
    "node_id": "f8707005-4630-4c9c-8403-c9c5964097f6",
    "name": "27.2.1-26B131",
    "tag": "vanilla",
    "created": 1763379298,
    "access_granted": false,
    "options": {
      "name": "27.2.1-26B131",
      "macos_version": "latest",
      "vcpu": 4,
      "vram": 8192,
      "disk_size": "128G",
      "node_id": "f8707005-4630-4c9c-8403-c9c5964097f6",
      "network_mode": "shared",
      "network_local": "forceon",
      "tag": "vanilla",
      "drain_node": true
    }
  }
}
```

A finished job:

```json
{
  "status": "OK",
  "message": "",
  "body": {
    "id": "2230cf19-698d-4ba6-99aa-6dd13bf37889",
    "status": "done",
    "progress": 1,
    "progress_known": true,
    "node_id": "f8707005-4630-4c9c-8403-c9c5964097f6",
    "name": "27.2.1-26B131",
    "tag": "vanilla",
    "template_id": "d937553f-ab5f-405a-8d91-198f5001794e",
    "created": 1763379298,
    "access_granted": false
  }
}
```
