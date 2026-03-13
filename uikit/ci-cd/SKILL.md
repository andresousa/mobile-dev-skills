---
name: ci-cd
description: When setting up CI/CD pipelines for UIKit apps, configuring Fastlane, GitHub Actions, Xcode Cloud, code signing, or TestFlight deployment. Use when the user says "CI/CD," "Fastlane," "GitHub Actions," "Xcode Cloud," "TestFlight," "code signing," "match," "Fastfile," "Appfile," or "deploy."
metadata:
  version: 1.0.0
  platform: uikit
  category: ci-cd
---

# CI/CD

Fastlane, GitHub Actions, and Xcode Cloud pipelines for building, signing, and deploying UIKit apps.

## Fastlane Setup

### Fastfile

```ruby
# fastlane/Fastfile
default_platform(:ios)

platform :ios do
  desc "Push to TestFlight"
  lane :beta do
    setup_ci                       # Creates temp keychain on CI
    match(type: "appstore",        # Fetch signing certs from repo
          readonly: true)
    increment_build_number(
      build_number: ENV["GITHUB_RUN_NUMBER"]
    )
    build_app(
      scheme: "MyApp",
      export_method: "app-store",
      clean: true
    )
    upload_to_testflight(
      skip_waiting_for_build_processing: true
    )
  end

  desc "Run tests"
  lane :test do
    run_tests(
      scheme: "MyApp",
      devices: ["iPhone 15"],
      clean: true,
      code_coverage: true
    )
  end

  desc "Submit for App Store review"
  lane :release do
    setup_ci
    match(type: "appstore", readonly: true)

    # Use latest TestFlight build
    deliver(
      submit_for_review: true,
      automatic_release: false,
      force: true,
      skip_metadata: false,
      skip_screenshots: true,
      precheck_include_in_app_purchases: false
    )
  end
end
```

### Matchfile

```ruby
# fastlane/Matchfile
git_url("https://github.com/your-org/certificates")
storage_mode("git")
type("appstore")
app_identifier("com.yourcompany.myapp")
team_id("ABCDE12345")
```

### Appfile

```ruby
# fastlane/Appfile
app_identifier("com.yourcompany.myapp")
apple_id("developer@yourcompany.com")
team_id("ABCDE12345")
itc_team_id("123456789")
```

## GitHub Actions Workflow

### TestFlight Deployment

```yaml
# .github/workflows/beta.yml
name: Beta
on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: macos-14
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4

      - name: Select Xcode
        run: sudo xcode-select -s /Applications/Xcode_15.4.app

      - name: Cache SPM packages
        uses: actions/cache@v4
        with:
          path: |
            ~/Library/Developer/Xcode/DerivedData/**/SourcePackages
          key: ${{ runner.os }}-spm-${{ hashFiles('**/Package.resolved') }}

      - name: Install Fastlane
        run: bundle install

      - name: Deploy to TestFlight
        env:
          MATCH_PASSWORD: ${{ secrets.MATCH_PASSWORD }}
          MATCH_GIT_BASIC_AUTHORIZATION: ${{ secrets.MATCH_GIT_AUTH }}
          APP_STORE_CONNECT_API_KEY_ID: ${{ secrets.ASC_KEY_ID }}
          APP_STORE_CONNECT_API_ISSUER_ID: ${{ secrets.ASC_ISSUER_ID }}
          APP_STORE_CONNECT_API_KEY_CONTENT: ${{ secrets.ASC_KEY_CONTENT }}
        run: bundle exec fastlane beta
```

### Pull Request Tests

```yaml
# .github/workflows/test.yml
name: Tests
on:
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: macos-14
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v4

      - name: Select Xcode
        run: sudo xcode-select -s /Applications/Xcode_15.4.app

      - name: Run tests
        run: |
          xcodebuild test \
            -scheme MyApp \
            -destination 'platform=iOS Simulator,name=iPhone 15' \
            -resultBundlePath TestResults.xcresult \
            -enableCodeCoverage YES \
            | xcpretty

      - name: Upload test results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: TestResults.xcresult
```

## Code Signing with Match

Match stores certificates and provisioning profiles in a private Git repo. All team members share the same signing identity.

```bash
# Initial setup (run once)
bundle exec fastlane match init

# Generate new certificates
bundle exec fastlane match appstore
bundle exec fastlane match development

# Read-only fetch on CI
bundle exec fastlane match appstore --readonly
```

### App Store Connect API Key

Prefer API keys over Apple ID for CI (no 2FA prompts):

```ruby
# In Fastfile or via environment variables
app_store_connect_api_key(
  key_id: ENV["ASC_KEY_ID"],
  issuer_id: ENV["ASC_ISSUER_ID"],
  key_content: ENV["ASC_KEY_CONTENT"],
  is_key_content_base64: true
)
```

## Xcode Cloud

Native CI/CD built into Xcode and App Store Connect. No Fastlane or third-party CI needed.

### Configuration

1. In Xcode: Product > Xcode Cloud > Create Workflow
2. Set start conditions (branch, PR, tag, schedule)
3. Choose actions: Build, Test, Analyze, Archive
4. Automatic code signing -- no match needed

### Custom Scripts

Place scripts in `ci_scripts/` at the project root:

```bash
#!/bin/bash
# ci_scripts/ci_post_clone.sh
# Runs after Xcode Cloud clones the repo

# Install tools if needed
brew install swiftlint

# Set build number from Xcode Cloud environment
if [ -n "$CI_BUILD_NUMBER" ]; then
    cd "$CI_PRIMARY_REPOSITORY_PATH"
    agvtool new-version -all "$CI_BUILD_NUMBER"
fi
```

```bash
#!/bin/bash
# ci_scripts/ci_pre_xcodebuild.sh
# Runs before each xcodebuild action

# Run SwiftLint
if command -v swiftlint &> /dev/null; then
    cd "$CI_PRIMARY_REPOSITORY_PATH"
    swiftlint --strict
fi
```

```bash
#!/bin/bash
# ci_scripts/ci_post_xcodebuild.sh
# Runs after each xcodebuild action

# Upload dSYMs to crash reporting service
if [ "$CI_XCODEBUILD_ACTION" = "archive" ]; then
    echo "Archive completed. Upload dSYMs here."
fi
```

### Xcode Cloud Environment Variables

| Variable | Description |
|----------|-------------|
| `CI_BUILD_NUMBER` | Auto-incrementing build number |
| `CI_BRANCH` | Current branch name |
| `CI_TAG` | Git tag (if triggered by tag) |
| `CI_COMMIT` | Full commit SHA |
| `CI_PRIMARY_REPOSITORY_PATH` | Path to cloned repo |
| `CI_XCODEBUILD_ACTION` | Current action (build, test, archive) |

## Gemfile

```ruby
# Gemfile
source "https://rubygems.org"

gem "fastlane", "~> 2.220"
gem "xcpretty", "~> 0.3"
```

## Rules

- DO use `match` with `readonly: true` on CI -- never generate certs in CI
- DO use App Store Connect API keys instead of Apple ID credentials on CI
- DO set `skip_waiting_for_build_processing: true` in TestFlight upload -- processing happens asynchronously
- DO cache SPM packages and DerivedData in GitHub Actions to speed up builds
- DO set a `timeout-minutes` on CI jobs -- runaway builds waste runner minutes
- DO use `setup_ci` in Fastlane when running on CI -- it creates a temporary keychain
- DON'T commit certificates, profiles, or API keys to the app repo -- use match's separate cert repo
- DON'T hardcode build numbers -- derive from `GITHUB_RUN_NUMBER` or `CI_BUILD_NUMBER`
- DON'T use `--allow-provisioning-updates` on CI -- it can create duplicate profiles
- DON'T run `pod install` on CI unless you use CocoaPods -- prefer Swift Package Manager
