# Unofficial Terraform Provider for Xata
A Terraform Provider for provisioning and managing [Xata](https://xata.io/) resources(Workspaces).

## Documentation: 
- https://registry.terraform.io/providers/TomiwaAribisala-git/xata/latest

## Requirements
- [Terraform](https://developer.hashicorp.com/terraform/downloads) >= 1.8
- [Go](https://golang.org/doc/install) >= 1.23
- XATA API KEY

## Usage 

### Provider Configuration
``` 
provider "xata" {
  apikey = "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"  # set your XATA_API_KEY
}
```

### Example: Create a Workspace 
```
resource "xata_workspace" "markspace" {
  name = "markspace"
}
```

### Example: Data Source 
```
data "xata_workspaces" "example" {}

output "example_workspaces" {
  value = data.xata_workspaces.example
}
```

## Contributing
- Fork and clone this repo
- Run `make install`
- Make data source changes `cd examples/workspaces` `&&` `terraform plan`
- Make resource changes `cd examples/workspace` `&&` `terraform apply` `&&` `terraform destroy`
- Submit a PR!

## Roadmap(Todo)
- Database(Provider Directory): List/Create/Read/Update/Delete
- Branch(Provider Directory): List/Create/Read/Update/Delete
- Table(Provider Directory): Create/Delete/Update

## Credits 
- [Terraform Provider Tutorial](https://developer.hashicorp.com/terraform/tutorials/providers-plugin-framework/providers-plugin-framework-provider)
- [Xata API Documentation](https://xata.io/docs/api-reference)
- [Xata Go Client](https://github.com/xataio/xata-go/blob/main/xata)

## Extras
If you use am, na you sabi, lmfao.
