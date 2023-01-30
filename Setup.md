`valifn-python` requires: [Git](https://git-scm.com/) 2.39+, [Docker](https://www.docker.com/) 20+

---

1. Clone this repository:

    ```bash
    git clone https://github.com/valispace/valifn-python.git
    ```

2. Create a [Personal Access Token (PAT) (classic)](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token#creating-a-personal-access-token-classic) with `public_repo` and `repo: status` scopes:

    <img width="100%" alt="PAT scopes" src="https://user-images.githubusercontent.com/108014795/215545856-93376c83-c11f-4aad-9b6c-7f942f0efd05.png">

3. Create a [repository secret](https://docs.github.com/en/actions/security-guides/encrypted-secrets#creating-encrypted-secrets-for-a-repository) named `REPO_ADMIN_TOKEN` with the created token:

    <img width="100%" alt="repository secret" src="https://user-images.githubusercontent.com/108014795/215548426-c12f0983-6940-47c9-b49b-e5fe5ae70581.png">

