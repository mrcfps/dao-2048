# 2048

![2048](https://oversea-ci.daocloud.io/api/badge/build/daocloud/dao-2048)

[English](#english) | [中文](#中文)

## English

2048 is a popular single-player sliding block puzzle game. The game's objective is to slide numbered tiles on a grid to combine them to create a tile with the number 2048.

### How to Play
- Use your **arrow keys** to move the tiles. 
- When two tiles with the same number touch, they **merge into one!**
- Reach **2048** to win!

### How to Run

#### Using Docker
1. Build the image:
   ```bash
   docker build -t 2048 .
   ```
2. Run the container:
   ```bash
   docker run -d -p 8080:80 2048
   ```
3. Open `http://localhost:8080` in your browser.

#### Running Locally
Simply open `index.html` in your web browser.

### Credits
This version is based on the original 2048 created by [Gabriele Cirulli](http://gabrielecirulli.com). It is also derived from the Docker Hub image [alexwhen/docker-2048](https://registry.hub.docker.com/u/alexwhen/docker-2048/), thanks to [alexwhen](https://github.com/alexwhen).

### License
This project is licensed under the MIT License - see the [LICENSE.txt](LICENSE.txt) file for details.

---

## 中文

2048 是一款深受喜爱的单人滑动方块拼图游戏。游戏的目标是在网格上滑动数字方块，将它们合并以创建一个带有数字 2048 的方块。每一回合都会多出一块写有 2 或者 4 的方块，当方块无法移动时游戏结束。

### 游戏玩法
- 使用 **方向键** 移动方块。
- 当两个具有相同数字的方块接触时，它们会 **合并为一个！**
- 凑出 **2048** 即可获胜！

### 如何运行

#### 使用 Docker
1. 构建镜像：
   ```bash
   docker build -t 2048 .
   ```
2. 运行容器：
   ```bash
   docker run -d -p 8080:80 2048
   ```
3. 在浏览器中打开 `http://localhost:8080`。

#### 本地运行
直接在浏览器中打开 `index.html` 即可。

### 鸣谢
本镜像源自于 Docker Hub 镜像 **[alexwhen/docker-2048](https://registry.hub.docker.com/u/alexwhen/docker-2048/)**，感谢开发者 **[alexwhen](https://github.com/alexwhen)** 的热心支持。

原版 2048 由 [Gabriele Cirulli](http://gabrielecirulli.com) 创建。

### 开源协议
本项目采用 MIT 协议开源 - 详情请参阅 [LICENSE.txt](LICENSE.txt) 文件。
