1. * 전체 흐름: Origin Repo -> winterIsHere Repo -> private Repo

1. 1. cloud9 접속(혹은 개인 저장소)

1. -- update winterIsHere Repo
1. 2. python-guide(winterishere) 오픈
1. 3. fetch => console: git fetch engMaster
1. 4. master 브랜치 checkout => console: git checkout master
1. 5. update => console: git pull engMaster master

1. -- update private Repo
1. 6. python-guide(mine) 오픈
1. 7. console: git checkout master
1. 8. fetch 받기 => console: git fetch groupMaster
1. 9. update => console: git pull groupMaster master
1. 10. console: git checkout korean
1. 11. Merge => console: git merge master

1. -- rebuild sphinx po file
1. 12. console: make gettext
1. 13. console: cd docs
1. 14. console: sphinx-intl update -p _build/locale -l ko
1. 15. git diff로 잘 비교해서 update된 문서들을 정리한다(#, fuzzy 로 검색하면 원문의 변경된 부분을 찾기 편리함)
1. 16. html build => console: make -e SPHINXOPTS="-D language='ko'" html
1. 17. 웹페이지에서 퇴고

1. -- 마무리
1. 18. commit => git commit -m "커밋 메시지는 심사숙고해"
1. 19. push => git push
1. 20. 내 github에서 New Merge Request!
1. 21. 검토 후 winterIsHere에서 Merge Request