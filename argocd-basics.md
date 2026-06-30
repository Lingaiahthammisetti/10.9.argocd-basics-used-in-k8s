# Argo CD Basics 

* Argo CD is a GitOps tool used to deploy applications to Kubernetes. It continuously watches a Git repository and makes sure the Kubernetes cluster matches the configuration stored in Git.

# Key Concepts
    * Git: Stores your Kubernetes YAML files (source of truth).
    * Application: Defines what to deploy, from where, and to which cluster.
    * Sync: Updates the cluster to match the Git repository.
    * OutOfSync: Git and the cluster are different.
    * Synced: Git and the cluster are the same.
    * Auto Sync: Automatically applies changes from Git to the cluster.
    * Self-Heal: Restores the cluster if someone makes manual changes.

# Simple Workflow
    * Update the Kubernetes YAML files in Git.
    * Push the changes to the repository.
    * Argo CD detects the changes.
    * Argo CD deploys the updates to Kubernetes.

* In one line: Argo CD automates Kubernetes deployments by keeping your cluster synchronized with your Git repository.


* Yes. The first time, you need to create the Argo CD Application in the Kubernetes cluster.

* Flow:
    * Push your Kubernetes YAML files to Git.
    * Apply the application.yaml file to the cluster.
    * Argo CD reads the Git repository and deploys the application.
    * Future changes only require pushing updates to Git; Argo CD syncs them automatically (if auto-sync is enabled).