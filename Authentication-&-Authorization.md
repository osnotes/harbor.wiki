[Version Used](https://github.com/osnotes/harbor/tree/20170617)

### Security Filter
[Security Filter](https://github.com/osnotes/harbor/blob/20170617/src/ui/filter/security.go) is a hook to collect the information for authentication and authorization for every request. The information includes

* [User information](https://github.com/osnotes/harbor/blob/20170617/src/common/models/user.go#L22)
* [Project manager](https://github.com/osnotes/harbor/blob/20170617/src/ui/projectmanager/pm.go#L23) is a manager through whom we can get the detail of all projects such as the members of a project. 
```golang
type ProjectManager interface {
	Get(projectIDOrName interface{}) (*models.Project, error)
	IsPublic(projectIDOrName interface{}) (bool, error)
	Exist(projectIDOrName interface{}) (bool, error)
	GetRoles(username string, projectIDOrName interface{}) ([]int, error)
	GetPublic() ([]*models.Project, error)
	GetByMember(username string) ([]*models.Project, error)
	Create(*models.Project) (int64, error)
	Delete(projectIDOrName interface{}) error
	Update(projectIDOrName interface{}, project *models.Project) error
	GetAll(query *models.ProjectQueryParam, base ...*models.BaseProjectCollection) ([]*models.Project, error)
	GetTotal(query *models.ProjectQueryParam, base ...*models.BaseProjectCollection) (int64, error)
	GetHasReadPerm(username ...string) ([]*models.Project, error)
}
```
Because access control in Harbor is based on project, it comes as no surprise that project manager is the essential part of the access control component.
* [Security context](https://github.com/osnotes/harbor/blob/20170617/src/common/security/context.go#L18) 

The information is stored with Golang's [context facility](https://blog.golang.org/context).

### Security context
[Security context](https://github.com/osnotes/harbor/blob/20170617/src/common/security/context.go) abstracts the operations related with authentication and authorization.
```golang
type Context interface {
	IsAuthenticated() bool
	GetUsername() string
	IsSysAdmin() bool
	HasReadPerm(projectIDOrName interface{}) bool
	HasWritePerm(projectIDOrName interface{}) bool
	HasAllPerm(projectIDOrName interface{}) bool
}
```
It has two implementations
* [RBAC Context](https://github.com/osnotes/harbor/blob/20170617/src/common/security/rbac/context.go)
* [Secret Context](https://github.com/osnotes/harbor/blob/20170617/src/common/security/secret/context.go)

Security context just provides information, it DOES NOT make decision on whether a request is allowed or not. It is typically used by the [API package](https://github.com/osnotes/harbor/tree/20170617/src/ui/api). That means it is controllers that make the decision whether a request is valid or not.

#### RBAC Context
TBD

### Secret Context
TBD