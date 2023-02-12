# :whale2: Project Docker Image

현재 프로젝트의 시스템 아키텍처에는 도커 컨테이너가 사용되지 않고 있습니다.  
그러나, 나만의집 프로젝트는 장기적인 관점에서 시스템 아키텍처의 재설계가 필요한 상황입니다.  
추후, Docker Container를 기반으로 배포를 진행할 예정이며, 프로젝트의 Docker Image는 build가 되어있습니다.  

<p>
<img src="https://user-images.githubusercontent.com/67851701/218299174-6afac629-0039-4bd0-8cd8-e5669cc93a4a.png" width="400">
</p>

다음 명령어를 통해, 나만의집 프로젝트의 Docker Image를 받을 수 있습니다.  
단, 현존하는 이미지는 최신 버전이 아니며, 추후 시스템 아키텍처 재설계와 함께 최신화 될 예정입니다.  
```bash
docker pull youngseoyoo/my-own-house
```
받은 도커 이미지는 다음 명령어를 통해 local에서 실행이 가능합니다.  
```bash
docker run -p 8000:8000 youngseoyoo/my-own-house
````
