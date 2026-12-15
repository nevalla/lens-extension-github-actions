# Changelog

What changed in each version of this extension, newest first.

## 0.4.1

- Loads in Lens builds that bundle zod 4: the extension declares the zod and `@k8slens/*` versions this Lens provides.

## 0.4.0

- CronJobs count as running the version their image is of, as Deployments do: listed as scheduled, or suspended, whether or not a Job of theirs ran since. Hovering the status tells when a Job of it last succeeded.
- A tooltip open on a dashboard table stays open while a check brings nothing new, instead of closing every 15 seconds or every minute.

## 0.3.0

- A new commit's workflow runs show as soon as they start: GitHub's answer for a commit can miss them for a while, so they are also taken from the repository's latest runs.
- A workflow, job or step in progress shows a turning ring, as on GitHub.
- A Kustomization or HelmRelease waiting for one it depends on shows as applying, not failing, and does not notify. It fails only when what it waits for fails to apply or is not found, which it names.
- **Stable for** shows for StatefulSets and DaemonSets too, such as Keycloak's: since the last of their pods became Ready. Hovering a name tells the workload's kind.
- A commit or release GitHub said has no workflow runs is asked again every 5 minutes, so a wrong answer no longer shows "—" until the next full check.

## 0.2.0

- The details panel of a commit or release lists what of the cluster runs it as Lens lists workloads: each workload with its namespace, ready pods, how long it has been stable and its status, and the Flux or Argo CD resource that deploys it, with its chart version; and the Kustomizations and Argo CD Applications applying it.
- A release without runs of its own no longer shows no workflows when the repository's default branch could not be read: the check fails with a warning and is tried again.

## 0.1.0

First release.

- A **GitHub Actions** item under each cluster in the navigator opens the cluster's dashboard: a health banner, and for each watched repository the latest commits or releases with their workflow results, the services the cluster runs of them and how far behind each is, and the Kustomizations applying a GitOps repository.
- Shows the Argo CD Application that deploys each service, and the Applications syncing a watched branch, with what each synced, is syncing, or failed to sync.
- Follows a newer build through Flux: selected by image automation, committed to the GitOps repository, applied by its Kustomization or HelmRelease, Helm chart upgrades (where migrations run), the rollout, or failing to apply, with Flux's message.
- **GitHub Actions settings** in every cluster's right-click menu: choose which repositories to watch for that cluster, following the commits of a branch, or releases with or without pre-releases, optionally only those whose tag matches a pattern such as `v*`.
- A status bar item shows how the cluster you are looking at stands, and opens its dashboard.
- Notifies when services go live on a newer version, CI fails, something fails to apply, or the cluster or GitHub cannot be read, for the clusters followed; each watch chooses which.
- Counts only the workflow runs a commit or release started, listing apart what GitHub records against it without it starting it, such as Dependabot's updates.
- Shows a commit's or release's details in a panel over the dashboard: its message, author and date, what of the cluster runs it, and its workflows with a timeline of their jobs. A tab of their own shows every step and the end of a failed job's log. Re-runs a failed workflow's failed jobs after confirming.
- A release with no workflow runs of its own shows those of the commit it was tagged on, on the repository's default branch.
- Says why reading GitHub fails and what to do, such as gh not installed or signed out, and pauses checking until you check again when only you can fix it.
- Checks GitHub through the GitHub CLI every 15 seconds while runs are unfinished or a deployment is under way, and once a minute for new commits otherwise. Links open commits, releases and Kubernetes resources.
