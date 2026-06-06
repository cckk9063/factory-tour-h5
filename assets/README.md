# 工厂视频素材

## 推荐下载源

### Pexels (免费商用)
https://www.pexels.com/search/factory/

推荐视频:
1. "Modern factory interior" - 智能展厅
2. "Industrial production line" - 生产车间
3. "Technology laboratory" - 研发中心
4. "Quality control inspection" - 质检中心
5. "Automated warehouse" - 智能仓库

### Pixabay (免费商用)
https://pixabay.com/videos/search/factory/

### Coverr (免费)
https://coverr.co/s?q=factory

## 下载后操作

1. 将视频重命名为:
   - scene1_showroom.mp4
   - scene2_production.mp4
   - scene3_rd.mp4
   - scene4_qc.mp4
   - scene5_warehouse.mp4

2. 放置到本目录 (assets/)

3. 运行替换脚本:
   python3 ../replace_videos.py \
     --scene1 ./assets/scene1_showroom.mp4 \
     --scene2 ./assets/scene2_production.mp4 \
     --scene3 ./assets/scene3_rd.mp4 \
     --scene4 ./assets/scene4_qc.mp4 \
     --scene5 ./assets/scene5_warehouse.mp4
