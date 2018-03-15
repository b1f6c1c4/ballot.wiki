# 生成

详见各个分支的`.travis.yml`文件。
- [`builder`](https://github.com/b1f6c1c4/ballot/blob/builder/.travis.yml) - 生成 docker image [`b1f6c1c4/ballot-builder`](https://hub.docker.com/r/b1f6c1c4/ballot-builder/)
- [`cryptor`](https://github.com/b1f6c1c4/ballot/blob/cryptor/.travis.yml) - 依赖 docker image [`b1f6c1c4/ballot-builder`](https://hub.docker.com/r/b1f6c1c4/ballot-builder/)，生成 docker image [`b1f6c1c4/ballot-cryptor`](https://hub.docker.com/r/b1f6c1c4/ballot-cryptor/)
- [`auth`](https://github.com/b1f6c1c4/ballot/blob/auth/.travis.yml) - 生成 docker image [`b1f6c1c4/ballot-auth`](https://hub.docker.com/r/b1f6c1c4/ballot-auth/)
- [`backend`](https://github.com/b1f6c1c4/ballot/blob/backend/.travis.yml) - 生成 docker image [`b1f6c1c4/ballot-backend`](https://hub.docker.com/r/b1f6c1c4/ballot-backend/)
- [`frontend`](https://github.com/b1f6c1c4/ballot/blob/frontend/.travis.yml) - 发布到 [Netlify CDN](https://app.netlify.com/sites/ballot-frontend)，可通过 [https://ballot.b1f6c1c4.info/](https://ballot.b1f6c1c4.info/) 访问

# 本地运行

## 前端
```sh
git checkout frontend
yarn
export API_URL=https://ballot-api.b1f6c1c4.info/api # 可以使用本机后端
yarn build
yarn start:prod
```
## 后端
```sh
git checkout master
docker-compose up -d
```
- 注1：`auth` `cryptor` `backend` 支持任意 scale，`nginx` `dockergen` `mongo` `redis` `rabbit` 不支持 scale。
- 注2：`/root/ballot` 目录用来存放数据。

# 功能

详见[用户故事](https://github.com/b1f6c1c4/ballot/blob/master/req/UserStory.md)。

# 实现

- 前端架构 `frontend`
  - 基本技术栈 React + Redux + Webpack
  - 关键技术包括 Redux-Saga, GraphQL, Material-UI, WebSocket 等
- 后端架构
  - `nginx` `dockergen` HTTPS反向代理，间接依赖 `backend`
  - `backend` 负责API，直接依赖 `mongo` `redis` `rabbit`，间接依赖 `cryptor` `auth`
    - 基本技术栈 NodeJS + GraphQL + Mongoose
    - 关键技术包括 ExpressJS, JWT, WebSocket 等
  - `cryptor` 负责密码学运算，直接依赖 `rabbit`
  - `auth` 负责验证用户名密码，直接依赖 `rabbit`
  - `mongo` 数据库
  - `redis` 调用限制
  - `rabbit` 消息队列
