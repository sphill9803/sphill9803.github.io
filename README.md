# sphill9803.github.io

장성필의 Physical AI · VLA 포트폴리오. 빌드 없는 정적 사이트(`index.html` + `assets/video/`)이며 GitHub Pages로 배포한다.

영상은 H.264 720p 무음 MP4로 변환해 두었다. 새 영상을 넣을 때도 같은 형식으로 변환한다.

```bash
ffmpeg -i input.mov -an -vf "scale='if(gt(iw,ih),1280,720)':-2,fps=30" \
  -c:v libx264 -preset veryfast -crf 28 -pix_fmt yuv420p -movflags +faststart assets/video/name.mp4
ffmpeg -ss 1.5 -i assets/video/name.mp4 -frames:v 1 -q:v 4 assets/video/name.jpg
```
