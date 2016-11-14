Welcome to the 2016fallcadp_hw wiki!

***
# 分組與子模組

1. 建立一個 2016fallcadp_bg2 的倉儲,其倉儲為組別使用並將其他6名(包含自己)那為此倉儲作為子模組
   * 組長:40223205
   * 組員:40223206、40423225、40423231、40423240、40423250
2. git clone https://github.com/40223205/2016fallcadp_bg2.git g2
   (_g2_為資料夾ID可以隨便取名或者不取那資料就會存放到_2016fallcadp_bg2_)
   進入到g2 輸入 git branch 確認分支是否在gh-pages
3. 在g2 的資料夾下輸入 git submodule add -b gh-pages [https://github.com/40223205/2016fallcadp_hw.git]   
(https://github.com/40223205/2016fallcadp_hw.git) 40223205
   將40223205的資料加為子模組，以此類推
4. 將全部組員加入後，即可推回去
   推回去的子模組會綁定版本
 
   * git add -A  (任所有的..)
   * git commit -m"AA"(AA位置可以打你的標籤)
   * git pull origin gh-pages (提交推送)        


# 組長更新子模組

1. git clone https://github.com/40223205/2016fallcadp_bg2.git g2 輸入git submodule init啟始子模組, 
   然後利用 git submodule update 取下子模組的對應版本資料 
2. 將所有子模組的對應版本更新到目前最新提交, 
   使用 git submodule foreach "(git checkout gh-pages; git pull)&"
3. 當利用上述指令完成更新子模組的對應版本之後, 必須進行提交推送, 
   將改版資料送到遠端, 之後則透過 git submodule update --init --recursive 將此對應版本的子模組取到近端

# Solvespace 繪製零件
### 繪製零件:http://solvespace.com/bracket.pl 
* Solvespace:https://vimeo.com/188134062
* OnShape:https://vimeo.com/189767174

### 練習 2D 繪圖:http://solvespace.com/2d.pl
* Solvespace:https://vimeo.com/191365819
* OnShape:https://vimeo.com/191464379


