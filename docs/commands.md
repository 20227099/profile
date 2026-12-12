## 자주 쓰는 명령
- 배포 전 백업: cp -r /var/www/html/day6 /root/day6-lab/backups/day6_$(date +%m%d_%H%M)
- 백업은 최근 3개만 남긴다. 3개가 넘으면 Claude는 지우지 않고,
  지울 폴더 이름을 사용자에게 알려 준다 (삭제는 사용자가 직접)
- 배포 (백업 후 실행): cp -r /root/day6-lab/site/* /var/www/html/day6/
- 확인: curl -I http://localhost/day6/
