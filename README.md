# build-info

A tiny composite action from the QuickCart GitHub Actions workshop. It creates a build ID from an app name, the short commit SHA and today's date, for example `quickcart-1a2b3c4-20261215`.

## Usage

```yaml
- name: Create a build ID
  id: info
  uses: puneetgavri/build-info@v1
  with:
    app-name: quickcart

- run: echo "Building ${{ steps.info.outputs.build-id }}"
```

## Inputs

| Name | Required | Description |
| --- | --- | --- |
| `app-name` | yes | Name of the app |

## Outputs

| Name | Description |
| --- | --- |
| `build-id` | The generated build ID |

## Versions

- `v1.0.0`: first release
- `v1`: always points at the latest `v1.x.y` release

> Instructor note: the `demo/tag-hijack` branch holds the commit used in the Day 1 tag-hijack demo. Never leave `v1` pointing at it.
