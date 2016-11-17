1. cloud9 접속(혹은 개인 저장소)
1. python-guide(winterishere) 오픈
1. fetch => console: git fetch engMaster
1. master 브랜치 checkout => console: git checkout master
1. update => console: git pull engMaster master
2. python-guide(mine) 오픈
1. console: git checkout master
1. fetch 받기 => console: git fetch groupMaster
1. update => console: git pull groupMaster master
1. console: git checkout korean
1. Merge => console: git merge master
1. console: make gettext
1. console: cd docs
1. console: sphinx-intl update -p _build/locale -l ko
1. git diff로 잘 비교해서 update된 문서들을 정리한다(#, fuzzy 로 검색하면 원문의 변경된 부분을 찾기 편리함)
1. html build => console: make -e SPHINXOPTS="-D language='ko'" html
1. 웹페이지에서 퇴고
1. commit => git commit -m "커밋 메시지는 심사숙고해"
1. push => git push
1. 내 github에서 New Merge Request!
1. 검토 후 winterIsHere에서 Merge Request