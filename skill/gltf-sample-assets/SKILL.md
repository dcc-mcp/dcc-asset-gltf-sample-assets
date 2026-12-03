---
name: gltf-sample-assets
description: Search and download Khronos glTF Sample Assets for testing and validation.
license: MIT
compatibility: "dcc-mcp-core 0.18+"
metadata:
  dcc-mcp:
    version: v0.1.0
    dcc: python
    layer: domain
    tags:
      - asset
      - gltf
      - khronos
      - sample-assets
      - download
    search-hint: "gltf sample assets, khronos sample models, glb, gltf validation, pbr test model"
    tools: tools.yaml
---

# glTF Sample Assets

Use this skill for Khronos glTF sample discovery and downloads. Preserve
per-model license and credit files with downloaded assets.

Search and file listing use GitHub's recursive tree without checking its
truncation flag, so results may be incomplete. Search also caps the returned
models at the requested limit. Downloads write by basename and can replace an
existing file in the output directory. Use a separate directory for each download
with the same basename; an initially empty directory does not prevent a later
download from replacing the first file.
