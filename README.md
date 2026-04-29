# dev-hub-ocp-install
Install for Red Hat Dev Hub

Heigh Level Steps

Operators Needed
- Developer Hub
- Dev Spaces
- Local Git Repo (gitea?)


Create a Dev Hub instance
- Create `Namespace` - `setup-rhdh`
- Define a Backstage Configuration (`app-config.yaml`) via ConfigMap
- Create a Dev Hub Instance (`"Backstage`)
- Configure authentication (via dynamic plugin)
- Update backstage configuration
- enable dynamic plugin caching
- Git repo integration
- ArgoCD integration
- Setup RBAC (user access to specific features, views, and catalog entities based on their roles, group, and other properties)
- Customize RHDH appearance
- TechDoc setup with external storage
- Set up Orchestrator (?)
