`valifn-python` requires: [Git](https://git-scm.com/) 2.39+, [Docker](https://www.docker.com/) 20+

---

1. Clone this repository:

    ```bash
    git clone https://github.com/valispace/valifn-python.git
    ```

2. Create a [Personal Access Token (PAT) (classic)](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token#creating-a-personal-access-token-classic) with `public_repo` and `repo: status` scopes:

    <img width="75%" alt="PAT scopes" src="https://user-images.githubusercontent.com/108014795/215545856-93376c83-c11f-4aad-9b6c-7f942f0efd05.png">

3. Create a [repository secret](https://docs.github.com/en/actions/security-guides/encrypted-secrets#creating-encrypted-secrets-for-a-repository) named `REPO_ADMIN_TOKEN` with the created token:

    <img width="75%" alt="REPO_ADMIN_TOKEN" src="https://user-images.githubusercontent.com/108014795/215548426-c12f0983-6940-47c9-b49b-e5fe5ae70581.png">

4. Create a [repository secret](https://docs.github.com/en/actions/security-guides/encrypted-secrets#creating-encrypted-secrets-for-a-repository) named `DOCKERHUB_USERNAME` with your [Docker Hub](https://hub.docker.com/) username:

    <img width="75%" alt="DOCKERHUB_USERNAME" src="https://user-images.githubusercontent.com/108014795/216594740-74ce1ed1-3441-4f40-9bd3-0697b4412674.png">

5. Create a [repository secret](https://docs.github.com/en/actions/security-guides/encrypted-secrets#creating-encrypted-secrets-for-a-repository) named `DOCKERHUB_TOKEN` with your [Docker Hub](https://hub.docker.com/) [Access Token](https://docs.docker.com/docker-hub/access-tokens/):

    <img width="75%" alt="image" src="https://user-images.githubusercontent.com/108014795/216599102-70287093-dd1e-4862-9e82-fa050b4e258a.png">
