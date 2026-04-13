# 纹理说明

本项目的地球纹理通过外部CDN加载，无需本地存储。

## 使用的纹理

- **夜间地球纹理**：`https://unpkg.com/three-globe@2.34.1/example/img/earth-night.jpg`
- **备用蓝色大理石纹理**：`https://unpkg.com/three-globe@2.34.1/example/img/earth-blue-marble.jpg`

## 降级方案

如果外部纹理加载失败，程序会自动使用 Canvas 生成的深色渐变纹理作为备用，确保地球始终可显示。
