# dotenv-cli PowerShell first-run note

## Summary

I tested `dotenv-cli` on Windows PowerShell and opened a small documentation PR adding a PowerShell usage example with expected output.

- Repository: https://github.com/entropitor/dotenv-cli
- Pull request: https://github.com/entropitor/dotenv-cli/pull/138
- Contribution type: README documentation
- Status: PR opened
- Reviewer: Mark Chevalier / mrcheval91

## What I tested

I checked whether the README gave Windows PowerShell users a direct example for loading a `.env` file before running a command.

The README mentioned that Unix-style environment variable syntax does not work on Windows, but did not include a PowerShell example.

## Environment

- Windows 11
- PowerShell 5.1.26100.8457
- Node v24.14.1
- npm 11.12.1
- dotenv-cli v11.0.0

## Test file

`.env`:

```text
MY_VAR=hello-from-powershell
```

## Command tested

```powershell
dotenv -e .env -- node -e "console.log(process.env.MY_VAR)"
```

## Output observed

```text
hello-from-powershell
```

## Result

The command worked in PowerShell with exit code 0 and no quoting issue.

## Contribution opened

PR:

https://github.com/entropitor/dotenv-cli/pull/138

Change:

- Added a short `### Windows / PowerShell` section
- Used the actual binary name: `dotenv`
- Included a tested command
- Included expected output
- README-only change

## Operator confidence

High.

The tool worked as expected once the PowerShell command shape was known. The documentation improvement is small, but it gives Windows users a direct first-run example.

## Notes

This was a docs-only contribution. No package code was changed.
