<!-- generated-from-docs: do not edit here, edit docs/data-sources/example_file.md in the repo -->


# yourprovider_example_file (Data Source)

Reads a text file.

## Example Usage

```terraform
data "yourprovider_example_file" "config" {
  path = "settings.txt"
}

output "content" {
  value = data.yourprovider_example_file.config.content
}
```

## Schema

### Required

- `path` (String) Path of the file to read.

### Read-Only

- `exists` (Boolean) Whether the file exists.
- `content` (String) File content; null when the file does not exist.
- `size` (Number) Size in bytes; null when the file does not exist.

---

*This page is generated from [`docs/data-sources/example_file.md`](https://github.com/MarkDomansky/terraform-provider-exchangeonlinemanagement/blob/main/docs/data-sources/example_file.md). Edits made here are overwritten.*

