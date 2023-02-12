# :shield: 프로젝트의 핵심은 보안

[나만의집 프로젝트가 해킹을 당한 사건](https://github.com/boostcampaitech4lv23recsys2/final-project-level3-recsys-12/wiki/개발-과정에서-프로젝트가-해킹당했습니다) 이후로 보안의 중요성을 절실히 깨닫고 있습니다.  
여러 보안 취약점을 공부하여 대처하기는 하였지만,  
프로젝트의 규모가 커지게 된다면 수많은 보안 취약점에 대하여 사람의 힘으로 대응하기에는 어려움이 많습니다.  
<br>
그렇다면, 보안이 검증된 코드만을 통합하는 것은 어떠할까요? 그리고 이 과정을 자동화하는것은 어떠할까요?  
지금은 프로젝트에 CI/CD가 적용되지 않았지만, 추후에는 지속적 통합 및 배포가 적용될 예정입니다.  
기존에는 Github Action을 사용하는 것을 검토하였지만,  
CI 과정에서 취약점 분석을 자동으로 수행하고, 검증된 코드만 통합하는 것이 필요하게 되었습니다.  
<br>
이러한 것이 가능한 CI/CD 오픈소스로 Jenkins를 찾게 되었습니다.  

# :man_cook: Jenkins란?

<p>
<img src="https://user-images.githubusercontent.com/67851701/218297097-bb10640b-55df-4079-9ba2-dbfff182477c.png" width="">
</p>

Jenkins는 프로젝트에 대한 지속적 통합 및 배포 환경을 쉽게 구축할 수 있도록 하는 오픈소스 자동화 서버이며,   
다양한 종류의 작업을 지원하기 위한 수많은 플러그인을 보유하고 있습니다.  
저희는 이러한 플러그인 중에서 소스코드의 취약점 분석을 수행하는 대표적인 오픈소스인 PMD, SpotBugs에 주목하였습니다.  

# :bug: PMD & SpotBugs

<p>
<img src="https://user-images.githubusercontent.com/67851701/218297515-a59ab5f5-1527-4fab-b431-d1eaf0c1a9e5.png" height="150">
<img src="https://user-images.githubusercontent.com/67851701/218297527-4e20f66d-667e-4a74-adfe-18b0c44dca41.png" height="150">
</p>

PMD와 Spotbugs는 Jenkins의 플러그인이며, CI 과정에서 소스 코드의 취약점 분석을 수행합니다.  
취약점 분석 수행 결과, 발견된 보안 취약점에 대한 정보를 등급에 따라 제공합니다.  
개발자는 이를 바탕으로 취약한 보안 사항을 점검하고 수정함으로서 프로젝트의 보안을 강화할 수 있습니다.  
다만, PMD와 SpotBugs는 Java 프로젝트에 대한 취약점 분석 플러그인으로서,  
python 프로젝트에 맞는 소스코드 보안약점 분석도구를 찾아야 합니다.  

# :snake: 마무리

<p>
<img src="https://user-images.githubusercontent.com/67851701/218298136-6c6b576b-2e03-40d5-90d4-90cb5833ff1a.png" width="400">
</p>

Python 프로젝트에 사용할 수 있는 소스코드 보안약점 분석도구로서, pylint와 RATS가 대표적임을 찾을 수 있었습니다.  
이러한 과정을 통해 프로젝트가 주로 사용하는 언어에 따라 사용할 수 있는 보안약점 분석 도구가 다르며,  
사용하고자 하는 목적에 따라 다양한 오픈소스를 사용할 수 있음을 알게 되었습니다.  
보안 강화는 개발자 스스로가 인지하고 신경을 써야합니다.  
가독성, 보안 등 관리가 잘 된 소스코드는 유지보수 및 운영에 필요한 리소스를 줄여줄 수 있습니다.  
이번 보안 사건을 계기로, 프로젝트의 보안 관리에도 철저한 개발자가 되고자 합니다!  

# Reference

[https://www.itworld.co.kr/news/107527](https://www.itworld.co.kr/news/107527)