---

copyright:
  years: 2016, 2026
lastupdated: "2026-12-07"

keywords: tool integrations, IBM Cloud Public, GitHub

subcollection: ContinuousDelivery

---

{{site.data.keyword.attribute-definition-list}}

# Configuring GitHub as a source repository in toolchains
{: #github}

{{site.data.keyword.contdelivery_short}} will be discontinued in the following regions on 12 February 2027: **au-syd**, **ca-tor**, **us-east**. Code Risk Analyzer will also be discontinued in all regions on that date. If a region has no active usage of these features, the features in that region may be discontinued earlier and stop accepting new instances. [Learn more](/docs/ContinuousDelivery?topic=ContinuousDelivery-faq_region_feature_consolidation)
{: important}

Configure GitHub in your IBM Cloud toolchain to manage source code, collaborate through pull requests, and trigger pipeline runs on code changes.
{: shortdesc}

{{site.data.keyword.ghe_short}} is an on-premises, web-based hosting service for Git repos.

GitHub Issues is a tracking tool that keeps your work and your plans all in one place. It is integrated with your development repo so that you can focus on important tasks.

You can configure GitHub as a tool integration in your toolchain so that you can manage source code in a new or existing repo on GitHub.com or your company's {{site.data.keyword.ghe_short}} instance. Engage in social coding through wikis, issue tracking, and pull requests.

If you are configuring this tool integration as you are creating the toolchain, follow these steps:

1. If you are storing your source code in a GitHub repo, in the Configurable Integrations section, click **GitHub**. If you are configuring this tool integration on {{site.data.keyword.cloud_notm}} Public, you must authorize {{site.data.keyword.cloud_notm}} to access GitHub by choosing **OAuth**, **Personal Access Token**, or **GitHub App**.

   * If you choose OAuth, click **Authorize** to go to the GitHub website. If you don't have an active GitHub session, you are prompted to log in. Click **Authorize Application** to allow {{site.data.keyword.cloud_notm}} to access your GitHub account. If you have an active GitHub session but you didn't enter your password recently, you might be prompted to enter your GitHub password to confirm.

   * If you choose Personal Access Token, you must enter the personal access token to use to authorize with GitHub to clone repos and perform other actions on your behalf. If you don't have a personal access token, you can follow the documentation on the GitHub website to create one. Make sure that your personal access token has `repo`, `delete_repo`, `read:user`, and `workflow` rights.

   * If you choose GitHub App, {{site.data.keyword.cloud_notm}} uses a GitHub App installation to authenticate with GitHub on your behalf instead of an OAuth token. GitHub Apps provide finer-grained permission control and do not depend on individual user credentials. Choose one of the following methods:

      * **Managed** — Use the IBM-provided GitHub App that is preconfigured for your GitHub server. Click **Authorize** to be redirected to GitHub, where you approve the app's access to your account.

      * **Custom** — Bring your own GitHub App. Enter the **App ID** and **Private Key** (PEM format) of a GitHub App that you have registered and installed on your repositories. The app must be installed on any repository you want to use with this integration. For more information about creating a GitHub App, see the [GitHub documentation](https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/about-creating-github-apps){: external}.

1. If you are using a repo on your own {{site.data.keyword.ghe_short}} server, in the Configurable Integrations section, click **Custom Server**.

   a. Type a title for your custom GitHub server, specify the root URL for the server, and enter your personal access token.

   b. If you don't have a personal access token, you can follow the documentation on the GitHub website to create one.

   c. If your GitHub server is air-gapped or is not accessible on the public internet, you can connect and integrate a {{site.data.keyword.deliverypipeline}} Private Worker to run on your own Kubernetes infrastructure to access internal or on-premises resources. For more information about {{site.data.keyword.deliverypipeline}} Private Workers, see [Working with {{site.data.keyword.deliverypipeline}} Private Workers](/docs/ContinuousDelivery?topic=ContinuousDelivery-private-workers).

   d. If your {{site.data.keyword.ghe_short}} server has a GitHub App registered, you can also choose the **GitHub App** authentication method and provide your App ID and Private Key, or use the managed app if one is preconfigured for your server.

1. Review the default target repo locations for the GitHub repos. Those repos are cloned from the sample repos. If needed, change the names of the target repos.


If you have a toolchain and are adding this tool integration to it, follow these steps:

1. From the {{site.data.keyword.cloud_notm}} console, click the **Menu** icon ![hamburger icon](images/icon_hamburger.svg) > **Platform Automation** > **Toolchains**. On the Toolchains page, click the toolchain to open its Overview page.
1. Click **Add tool**.
1. In the Tool Integrations section, click **GitHub**.
1. Click the GitHub server that you want to use.
1. If you have a GitHub or {{site.data.keyword.ghe_short}} repo and want to use it, for the repository type, click **Existing** and type the URL.
1. If you want to use a new GitHub or {{site.data.keyword.ghe_short}} repo, type a name for the repo, type the URL for the repo that you are cloning or forking, and select the repository type:

   a. To create an empty repo, click **New**.

   b. To create a copy of a GitHub or {{site.data.keyword.ghe_short}} repo, click **Clone**.

   c. To fork a GitHub or {{site.data.keyword.ghe_short}} repo so that you can contribute changes through pull requests, click **Fork**.

1. If you are a GitHub.com user with an upgraded account, or you selected a {{site.data.keyword.ghe_short}} server and you want to make a new private repo on the server, select the **Make this repository private** checkbox.
1. If you want to use GitHub's Issues for issue tracking, select the **Enable GitHub Issues** checkbox.
1. If you want to track the deployment of code changes by creating tags and comments on commits, and labels and comments on issues that are referenced by the commits, select the **Track deployment of code changes** checkbox.
1. Click **Create Integration**.
1. From your toolchain's Overview page, on the **Repositories** card, click the GitHub or {{site.data.keyword.ghe_short}} repo that you want to work with. Depending on the repo that you selected, either the GitHub website or your company's {{site.data.keyword.ghe_short}} repo opens, where you can view the contents of the repo.
1. If you enabled GitHub Issues, click **GitHub Issues** to open it. You can use this instance of GitHub Issues for your entire toolchain, even if the toolchain contains multiple GitHub or {{site.data.keyword.ghe_short}} repos.

   If you don't have admin privileges for the repo that you are linking to, your integration is limited because you can't use a webhook. Webhooks are required to automatically run a pipeline when a commit is pushed to the repo. Without a webhook, you must start your pipelines manually.
   {: tip}

## Configuring GitHub by using the API
{: #github-config-parameters}

The GitHub tool integration supports the following configuration parameters that you can use with the [Toolchain HTTP API and SDKs](https://cloud.ibm.com/apis/toolchain){: external} when you [create](https://cloud.ibm.com/apis/toolchain#create-tool){: external}, [read](https://cloud.ibm.com/apis/toolchain#get-tool-by-id){: external}, and [update](https://cloud.ibm.com/apis/toolchain#update-tool){: external} tool integrations.

You must specify the `tool_type_id` property in the request body with the `githubconsolidated` value.
{: important}

| Parameter | Usage | Type | Terraform argument | Description |
| --- | --- | --- | --- | --- |
| api_root_url | optional, updatable | String | api_root_url | The URL of the API root for the GitHub server. |
| api_token | optional, updatable | Password | api_token | The Personal Access Token (PAT). This parameter is required only if the `auth_type` is set to `pat`, otherwise it is ignored. |
| auth_type | optional, updatable | String | auth_type | Set the authentication method to use to access the Git provider. Valid values are `oauth`, `pat`, and `github_app`. When `github_app` is specified, authentication uses a GitHub App installation token instead of a user OAuth token or PAT. |
| auto_init | optional, immutable, `Default: false` | Boolean | auto_init | Set this value to `true` to initialize this repo with a readme file. This parameter is used only when you create a repo. |
| blind_connection | optional, updatable, `Default: false` | Boolean | blind_connection | Setting this value to true means the server is not addressable on the public internet. {{site.data.keyword.cloud_notm}} can't validate the connection details you provide. Certain functionality that requires API access to the git server will be disabled. Delivery pipeline will only work using a private worker that has network access to the git server. |
| default_branch | optional, updatable | String | default_branch | The default branch of the Git repo. |
| enable_traceability | optional, updatable, `Default: false` | Boolean | enable_traceability | Set this value to `true` to track the deployment of code changes by creating tags, labels and comments on commits, pull requests, and referenced issues. |
| git_id | optional, immutable | String | git_id | Set this value to `github` for github.com, or to the GUID of a custom GitHub Enterprise server. |
| github_app_auth_method | optional, updatable | String | github_app_auth_method | The GitHub App authentication method to use when `auth_type` is `github_app`. Set to `managed` to use the IBM-provided GitHub App (default), or `custom` to supply your own GitHub App credentials via `github_app_credential_app_id` and `github_app_credential_private_key`. |
| github_app_credential_app_id | optional, updatable | String | github_app_credential_app_id | The GitHub App ID for a custom GitHub App. Required when `github_app_auth_method` is `custom`. |
| github_app_credential_private_key | optional, updatable | Password | github_app_credential_private_key | The RSA private key (PEM format) for a custom GitHub App. Required when `github_app_auth_method` is `custom`. The key is stored encrypted. |
| has_issues | optional, updatable, `Default: true` | Boolean | toolchain_issues_enabled | Set this value to `true` to enable issues on the GitHub repo and add an Issues tool card to the toolchain. Set the value to `false` to remove the tool integration card from the toolchain. This setting does not impact whether issues are enabled on the GitHub repo itself. |
| integration_owner | optional, updatable | String | integration_owner | Select the user that the Git operations are performed as. |
| owner_id | optional, immutable | String | owner_id | The GitHub user or organization that owns the repo. This parameter is required when you create a repo, or clone or fork a repo. This value is computed when you link to an existing repo. |
| private_repo | optional, immutable, `Default: false` | Boolean | private_repo | Set this value to `true` to make the repo private when you create a repo or clone or fork a repo. This parameter is not used when you link to an existing repo. |
| repo_id | optional, immutable | String | repo_id | The ID of the GitHub repo. |
| repo_name | optional, immutable | String | repo_name | The name of the GitHub repo to create. This parameter is required when you create a repo, or clone or fork a repo. This value is computed when you link to an existing repo. |
| repo_url | optional, immutable | String | repo_url | The URL of the GitHub repo for this tool integration. This parameter is required when you link to an existing repo. This value is computed when you create a repo, or clone or fork a repo. |
| root_url | optional, updatable | String | root_url | The Root URL of the server. e.g. https://github.example.com |
| source_repo_url | optional, immutable | String | source_repo_url | The URL of the repo that you are forking or cloning. This parameter is required when you fork or clone a repo. It is not used when you create a repo or link to an existing repo. |
| title | optional, updatable | String | title | The title of the server. e.g. My GitHub Enterprise Server |
| token_url | optional, updatable | String | token_url | The token URL that is used to authorize with the GitHub server. |
| type | required, immutable | String | type | The operation to perform to initialize the new tool integration. Use `new` to create a Git repo, `clone` to clone an existing repo into a new Git repo, `fork` to fork an existing Git repo, or `link` to link to an existing Git repo. |
{: caption="GitHub tool integration parameters" caption-side="bottom"}

## Using GitHub App authentication
{: #github-app-auth}

A GitHub App is an integration that you register on GitHub and install on an organization, a personal account, or individual repositories. When you select the **GitHub App** authentication method, {{site.data.keyword.cloud_notm}} authenticates with GitHub as an application instead of with a user's OAuth token or PAT. For more information, see [About authentication with a GitHub App](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/about-authentication-with-a-github-app){: external}.

### Benefits of GitHub App authentication
{: #github-app-benefits}

Compared to OAuth and PAT authentication, GitHub App authentication provides the following benefits:

* **Fine-grained permissions**: The app has only the repository permissions that it needs. OAuth and PAT scopes such as `repo` are broader.
* **Repository-level access**: Access is limited to the repositories where the app is installed or authorized.
* **Improved security**: Tokens are issued by GitHub, are limited to the app's permissions, and do not expose your GitHub password or a long-lived personal token.
* **Automated token management**: You don't create, paste, or rotate tokens. {{site.data.keyword.cloud_notm}} obtains and refreshes the tokens that it needs.

For more information, see [Differences between GitHub Apps and OAuth apps](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/differences-between-github-apps-and-oauth-apps){: external}.

### Choosing between Managed and Custom GitHub Apps
{: #github-app-managed-custom}

You select the method in the console or by setting `github_app_auth_method` in the API. For more information, see [Configuring GitHub by using the API](#github-config-parameters).

* **Managed** (`managed`): You use the GitHub App that {{site.data.keyword.cloud_notm}} provides. You authorize it on GitHub, and {{site.data.keyword.cloud_notm}} stores and uses the resulting credentials.
* **Custom** (`custom`): You create and own the GitHub App. You give {{site.data.keyword.cloud_notm}} the App ID and a private key, and you install the app on your repositories.

| Characteristic | Managed | Custom |
| --- | --- | --- |
| Who owns the GitHub App | {{site.data.keyword.cloud_notm}} | You |
| Who defines the app permissions | {{site.data.keyword.cloud_notm}} | You |
| What you provide | Authorization on GitHub (**Authorize**) | **App ID** and **GitHub App Private Key** (PEM format) |
| Token that {{site.data.keyword.cloud_notm}} uses | User-to-server token (`ghu_`) | Installation access token (`ghs_`) |
| Acts as | The GitHub app on behalf of the user who authorized it | The app installation |
| Who manages the credentials | {{site.data.keyword.cloud_notm}} | You manage the private key. {{site.data.keyword.cloud_notm}} stores it encrypted. |
| How you grant repository access | Select repositories when you authorize | Install the app and select repositories on GitHub |
{: caption="Comparison of Managed and Custom GitHub App authentication" caption-side="bottom"}

**Which method should you choose?**

The right method depends on how much control you want over the GitHub App.

* Choose **Managed** if you want to authorize an app that {{site.data.keyword.cloud_notm}} provides, without creating or maintaining a GitHub App yourself.
* Choose **Custom** if you want to:
   * Control the app's name, ownership, and exact permissions.
   * Run the integration independently of the GitHub account of the person who authorized it.
   * Meet an organization policy that requires apps to be owned and installed by the organization.

A managed app acts on behalf of the user who authorized it. Its access is limited to the app's permissions and to what that user can access. If the user loses access to a repository or revokes the authorization, the integration stops working until someone authorizes it again.
{: note}

### How GitHub App authentication works
{: #github-app-flow}

The two methods use different tokens. For more information about each token type, see [About authentication with a GitHub App](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/about-authentication-with-a-github-app){: external}.

**Managed: user-to-server token (`ghu_`)**

The `ghu_` prefix identifies a GitHub user-to-server token (called a *user access token* in GitHub's documentation). It acts on behalf of the user who authorized the app.

1. You select **GitHub App** and **Managed**, and then click **Authorize**.
1. On GitHub, you approve the {{site.data.keyword.cloud_notm}}-provided app and choose the repositories that it can access.
1. GitHub returns a user-to-server token (`ghu_`) to {{site.data.keyword.cloud_notm}}, which stores it and uses it to access the authorized repositories.

**Custom: installation access token (`ghs_`)**

The `ghs_` prefix identifies a GitHub App installation access token. It acts as the app installation, and GitHub issues it in exchange for the app's private key.

1. You create the app, configure its permissions, generate a private key, and install the app. See [Configuring Custom GitHub App authentication](#github-app-custom-setup).
1. You enter the **App ID** and **GitHub Private Key** in {{site.data.keyword.cloud_notm}}.
1. {{site.data.keyword.cloud_notm}} uses the App ID and private key to authenticate as the app. It then generates short-lived installation access tokens (`ghs_`) and uses them to call the GitHub API. When a token expires, {{site.data.keyword.cloud_notm}} generates a new one. For more information, see [Authenticating as a GitHub App installation](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-as-a-github-app-installation){: external}.

The `ghu_` and `ghs_` prefixes are the token types that GitHub issues. You don't configure, enter, or manage these tokens. {{site.data.keyword.cloud_notm}} handles them for you. For more information, see [GitHub's token formats](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-authentication-to-github#githubs-token-formats){: external}.
{: note}

With either method, {{site.data.keyword.cloud_notm}} validates the credential and the app's access to the repository when you save the tool integration.

### Prerequisites
{: #github-app-prereqs}

* A toolchain, or permission to create one. For more information, see [Creating toolchains](/docs/ContinuousDelivery?topic=ContinuousDelivery-toolchains_getting_started).
* A GitHub.com or {{site.data.keyword.ghe_short}} account that can access the repositories that you want to use.
* For Custom authentication, permission to register and install a GitHub App. For an organization, you must be an organization owner or an app manager. For a personal account, you must own the account. For more information, see [Registering a GitHub App](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/registering-a-github-app){: external} and [GitHub App Manager role](https://docs.github.com/en/organizations/managing-peoples-access-to-your-organization-with-roles/roles-in-an-organization#github-app-managers){: external}.
* Recommended for Custom authentication: an {{site.data.keyword.secrets-manager_short}} instance that is added to the toolchain as a [tool integration](/docs/ContinuousDelivery?topic=ContinuousDelivery-secretsmanager), to store the private key. You can also paste the contents of the `.pem` file directly into the integration.

### Recommended practices for Custom GitHub Apps
{: #github-app-rules}

Follow these practices when you create a Custom GitHub App:

* **Use one app per team.** Each team controls its own repository access and keys, and a problem affects only that team.
* **Register the app under an organization.** Don't use a personal account, so that the app doesn't depend on one person.
* **Install the app on selected repositories only.** Avoid **All repositories**.
* **Store the private key in {{site.data.keyword.secrets-manager_short}}.** This is the recommended option. Don't keep the key in files, source control, or chat messages.

### Configuring Managed GitHub App authentication
{: #github-app-managed-setup}

You are responsible only for authorizing the app and choosing its repositories. {{site.data.keyword.cloud_notm}} manages the app and the credentials.

1. Start to add or edit a GitHub tool integration, as described earlier in this topic.
1. For the authentication method, select **GitHub App**, and then select **Managed**.
1. Click **Authorize**. GitHub opens. If you don't have an active GitHub session, you are prompted to log in.
1. On the GitHub authorization page, approve the app. Select **All repositories**, or select **Only select repositories** and include every repository that the toolchain uses.
1. Return to {{site.data.keyword.cloud_notm}}, complete the remaining integration settings, and click **Create Integration** (or save your changes).
1. [Verify the configuration](#github-app-verify).

To change the repositories later, go to your GitHub account settings, click **Applications > Authorized GitHub Apps**, and update the repository access for the app.

### Configuring Custom GitHub App authentication
{: #github-app-custom-setup}

Steps 1 - 5 are performed on GitHub (or on your {{site.data.keyword.ghe_short}} server), plus {{site.data.keyword.secrets-manager_short}} if you store the private key there. Steps 6 and 7 are performed in {{site.data.keyword.cloud_notm}}.

#### Step 1. Create a GitHub App
{: #github-app-create}

1. On GitHub, go to your organization settings, and navigate to **Developer settings > GitHub Apps**. Click **New GitHub App**. Register the app under the organization, not under a personal account.
1. Enter a **GitHub App name** and a **Homepage URL**. These values identify the app. They are required by GitHub and are not used for authentication. GitHub App names must be unique, so use a name that identifies your team.
1. Under **Webhook**, clear the **Active** checkbox. The integration creates repository webhooks by using the app's **Webhooks** repository permission (see step 2), so the app's own webhook is not needed.
1. Under **Where can this GitHub App be installed?**, select **Only on this account**, unless the app must be installed on other accounts.

For more information, see [Registering a GitHub App](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/registering-a-github-app){: external}.

Don't click **Create GitHub App** until you complete step 2. You can also change permissions after you create the app.
{: tip}

#### Step 2. Configure permissions
{: #github-app-permissions}

Under **Permissions > Repository permissions**, set the permissions in the following table. Always grant the mandatory permissions, which are the minimum. Grant the optional permissions only if they apply to how you use the toolchain. If you grant fewer permissions than a feature needs, that feature fails. If you change permissions after the app is installed, GitHub asks the installation owner to accept the new permissions.

| Permission | Access level | Why it is needed | Required |
| --- | --- | --- | --- |
| Metadata | Read-only | Required by GitHub for all GitHub Apps. Reads basic repository information. | Mandatory |
| Contents | Read-only (minimum). Read and write if the toolchain writes to the repository. | Reads repository files, branches, tags, and commits. Write access is needed to write files, branches, tags, and commits. | Mandatory |
| Commit statuses | Read and write | Reports pipeline status on commits. | Mandatory |
| Pull requests | Read-only (minimum). Read and write if you use pull request tracking. | Reads pull requests. Write access supports pull request tracking. | Mandatory |
| Checks | Read and write | Reports pipeline results as check runs on commits and pull requests. | Optional. Required if you report pipeline results as check runs. |
| Webhooks | Read and write | Creates the repository webhook that triggers a pipeline on Git events such as a commit push or pull request. Without it, you must start pipelines manually. | Optional. Required if pipelines are triggered by Git events. |
| Issues | Read and write | Supports GitHub Issues for issue tracking and deployment traceability. | Optional. Required if you use GitHub Issues or deployment traceability. |
| Administration | Read and write | Sets up branch protection. | Optional. Required if you need to set up branch protection. |
| Workflows | Read and write | Allows pipelines to trigger GitHub Actions. | Optional. Required if your pipelines trigger GitHub Actions. |
{: caption="Repository permissions for a custom GitHub App" caption-side="bottom"}

For more information about webhooks, see [Managing webhooks for a GitHub App](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/using-webhooks-with-github-apps){: external}. For more information about permissions, see [Choosing permissions for a GitHub App](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app){: external}.

After you set the permissions, click **Create GitHub App**.

#### Step 3. Generate a private key and note the App ID
{: #github-app-private-key}

1. On the app's settings page in GitHub, in the **About** section, copy the numeric **App ID**. Do not copy the **Client ID**. You enter the App ID in {{site.data.keyword.cloud_notm}}.
1. In the **Private keys** section, click **Generate a private key**. GitHub downloads a `.pem` file. GitHub does not store the key and cannot show it again.
1. Store the key. The recommended option is {{site.data.keyword.secrets-manager_short}}:
   1. Open the `.pem` file in a text editor and copy its full contents.
   1. In your {{site.data.keyword.secrets-manager_short}} instance, click **Secrets > Add**, and select **Other** to create an [arbitrary secret](/docs/secrets-manager?topic=secrets-manager-arbitrary-secrets).
   1. Save the full `.pem` contents as the secret value, in string format.
   1. Delete the downloaded `.pem` file.

   If you don't use {{site.data.keyword.secrets-manager_short}}, keep the `.pem` file until you complete step 6, and then delete it.

Treat the key like a password: anyone who has the key can authenticate as the app.
{: important}

For more information, see [Managing private keys for GitHub Apps](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/managing-private-keys-for-github-apps){: external}.

#### Step 4. Install the GitHub App
{: #github-app-install}

1. On the app's settings page, click **Install App** in the sidebar.
1. Next to the organization or account that owns the repositories, click **Install**.

An app that is created but not installed cannot access any repository, and {{site.data.keyword.cloud_notm}} cannot validate the credential. For more information, see [Installing your own GitHub App](https://docs.github.com/en/apps/using-github-apps/installing-your-own-github-app){: external}.

#### Step 5. Select the repositories
{: #github-app-select-repos}

1. On the installation page, select **Only select repositories**. Avoid **All repositories**.
1. Select every repository that your toolchains use, including repositories that have Git triggers (so that webhooks can be created).
1. Click **Install** (or **Save** if you are changing an existing installation).

You can change the selection later by editing the installation in GitHub. Add each new repository that you want to use with a toolchain.
{: tip}

#### Step 6. Configure the GitHub integration in {{site.data.keyword.cloud_notm}}
{: #github-app-configure}

1. Open the toolchain. To add an integration, start as described in the earlier sections of this topic. To update an existing integration, go to its tool card and open its configuration settings. If you use {{site.data.keyword.ghe_short}}, select your server.
1. Change the **Authentication Method** to **GitHub App**.
1. Select **Use a Custom GitHub App** (**Custom**).
1. In **App ID**, enter the App ID from step 3.
1. In **GitHub App Private Key**, provide the private key from step 3:
   * Recommended: select the secret from {{site.data.keyword.secrets-manager_short}} that contains the `.pem` contents. The secret must be an arbitrary secret in string format.
   * Alternatively, paste the full contents of the `.pem` file.
1. After {{site.data.keyword.cloud_notm}} validates the App ID and key, the **Repository type** and **Repository URL** fields are displayed. Enter the repository information.
1. Complete the remaining integration settings, then click **Create Integration** (or save your changes).

If you use the API or Terraform, set `auth_type` to `github_app`, `github_app_auth_method` to `custom`, and provide `github_app_credential_app_id` and `github_app_credential_private_key`. The private key is stored encrypted.

#### Step 7. Verify the configuration
{: #github-app-verify}

When you save the integration, {{site.data.keyword.cloud_notm}} validates the credential by calling the GitHub API. If the app is not installed on the repository, you receive an error that asks you to install the app first.

To confirm that the configuration works:

1. Check that the integration is saved without an error and that its card is displayed on the toolchain's Overview page.
1. On the **Repositories** card, click the repository to confirm that it opens on GitHub.
1. If your pipelines use a Git trigger, open the repository **Settings > Webhooks** on GitHub and confirm that a webhook exists. Then push a commit and confirm that the pipeline runs.
1. Optionally, on GitHub, open the organization **Settings > Installed GitHub Apps** to confirm the app's repository access.

### Rotating the private key
{: #github-app-rotate-key}

1. In GitHub, generate a new private key for the app.
1. Update the key:
   * If the integration uses a {{site.data.keyword.secrets-manager_short}} secret, update the secret with the contents of the new `.pem` file. You don't need to update the tool integration.
   * If you pasted the key, edit the tool integration and paste the contents of the new `.pem` file into **GitHub App Private Key**.
1. [Verify the configuration](#github-app-verify).
1. In GitHub, delete the old private key.

### Troubleshooting GitHub App authentication
{: #github-app-troubleshooting}

The following table lists the most common problems. For more information about installation errors, see [Why is my GitHub App integration failing with a "GitHub App is not installed" error?](/docs/ContinuousDelivery?topic=ContinuousDelivery-troubleshoot-github-app-not-installed) For other Git integration problems, see [Troubleshooting for GitHub, GitLab, and {{site.data.keyword.gitrepos}}](/docs/ContinuousDelivery?topic=ContinuousDelivery-troubleshoot-git).

| Problem | Likely cause | Resolution |
| --- | --- | --- |
| The App ID is rejected. | The **App ID** is incorrect, for example the client ID or installation ID was entered. | On GitHub, open **Developer settings > GitHub Apps**, select the app, and copy the numeric **App ID** from the **About** section. |
| The private key is rejected. | The key is incomplete, was modified when copied, or belongs to a different app. | Make sure that the key, or the {{site.data.keyword.secrets-manager_short}} secret that contains it, has the full contents of the `.pem` file as downloaded. If you can't find the file, [generate a new private key](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/managing-private-keys-for-github-apps){: external} and [update the key](#github-app-rotate-key). |
| `GitHub App is not installed on {owner}/{repo}` | The app is not installed on the account that owns the repository, or the installation doesn't include the repository. | Custom: complete [step 4](#github-app-install) and [step 5](#github-app-select-repos). Managed: authorize the app again and include the repository. |
| An operation fails for one feature, such as no pipeline starting on a commit push, or status or issues not updating. | The app is missing a repository permission. | Compare the app's permissions with the [permissions table](#github-app-permissions), add the missing permission, and accept the updated permissions on the installation. |
| The integration worked previously and now fails with an authentication error. | Custom: the private key was revoked, or the app was deleted, suspended, or uninstalled. Managed: the authorization was revoked, or the authorizing user lost access to the repository. | Custom: generate a new private key, [update the key](#github-app-rotate-key), and confirm that the app is installed. Managed: edit the integration and click **Authorize** again. |
{: caption="Troubleshooting GitHub App authentication" caption-side="bottom"}
