```
# https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions

name: Deploy to GHCR
on:
  push:
    branches: ['release']
env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}
jobs:
  build:
    runs-on: ubuntu-20.04 # ubuntu-latest (22.04)
    steps:
      - name: Checkout repository with submodules
        uses: actions/checkout@v3
        with:
          submodules: recursive
      - name: Checkout private repositories
        uses: actions/checkout@v3
        with:
          repository: ashbabu/continuum_robot
          path: catkin_ws/src/continuum_robot
          ssh-key: ${{ secrets.SSH_PRIVATE_KEY }}
          ref: "release"
      - name: Log in to the Container registry
        uses: docker/login-action@v2
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Build and push Docker image
        uses: docker/build-push-action@v4
        with:
          context: .
          push: true
          tags: ghcr.io/ashbabu/continuum_robot:latest
          secrets: |
            GIT_AUTH_TOKEN=${{ secrets.GITHUB_TOKEN }}
#        run: |
#          docker build . --tag ghcr.io/ashbabu/continuum_robot:latest
#          docker push ghcr.io/ashbabu/continuum_robot:latest

```
### Some explanations
#### 1.
```
      - name: Checkout private repositories
        uses: actions/checkout@v3
        with:
          repository: ashbabu/continuum_robot
          path: catkin_ws/src/continuum_robot
          ssh-key: ${{ secrets.SSH_PRIVATE_KEY }}
          ref: "release"
```
Here `continuum_robot` is a private repository owned by `ashbabu`. The best way to checkout (or `git clone`) such a repository is as follows.

* Create a new SSH key pair (`example_ssh_key` and `example_ssh_key.pub`) on your computer as in [here](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#generating-a-new-ssh-key).  

* Put the public key (`example_ssh_key.pub`) in the private dependency repo's Deploy keys [here](https://stackoverflow.com/questions/57612428/cloning-private-github-repository-within-organisation-in-actions/70283191#70283191)
* Put the private key (`example_ssh_key`) in the app repo's Actions secrets under the name `SSH_PRIVATE_KEY` [here](https://github.com/ashBabu/continuum_robot/settings/secrets/actions)
* `ref` is for the branch name to checkout

#### 2.
```
      - name: Build and push Docker image
        uses: docker/build-push-action@v4
        with:
          context: .
          push: true
          tags: ghcr.io/ashbabu/continuum_robot:latest
          secrets: |
            GIT_AUTH_TOKEN=${{ secrets.GITHUB_TOKEN }}
```
In the `Dockerfile`, there is a line `COPY catkin_ws/src/continuum_robot /root/catkin_ws/src/`. Here, `catkin_ws/src/continuum_robot` is where our private repository is checked out. To have this available for `docker` to see it, the line `context: .` is provided.

#### 3.
* Follow [this](https://docs.github.com/en/packages/learn-github-packages/connecting-a-repository-to-a-package#connecting-a-repository-to-a-user-owned-package-on-github) to link your repository to the package that you have created


## Method 2: clone a private repo
In this [Dockerfile](https://github.com/ashBabu/Utilities/blob/master/docker_deployment/Dockerfile#L39), the [github workflow](https://github.com/ashBabu/Utilities/blob/master/docker_deployment/deply_to_ghcr_ros2.yml#L71) sets the `ARG` for the Dockerfile. The most important thing here is the `GH_TOKEN` which set by 
* Adding a `New repository secret` under the corresponding repository with the name `GH_TOKEN` or anything
![image](https://github.com/user-attachments/assets/12f8fce1-98af-4d82-98a1-55e4b36e79a4)

## Deployment
* create a new branch `release`
* This [on push](https://github.com/ashBabu/Utilities/blob/master/docker_deployment/deply_to_ghcr_ros2.yml#L5) will ensure that any update to the release branch would trigger a workflow run
* In general, deployment requires the most updated version of the codes. These will be available in `main` only after a PR is merged. So running github actions on `main` does not make sense or only after the PR is merged. But when we make a release, make sure a significant change is done to the code by merging a few PRs. This is the reason why a release branch is created.

