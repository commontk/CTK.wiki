A core developer should follow these steps to create a release of CTK.

The release is named according to the `YYYY.0M.0D.MICRO` date-based versioning scheme, as documented at [calver.org](https://calver.org).

1. Make sure that all CI tests are passing.

1. Download the source code:

    ```bash
    cd /tmp && \
    git clone git@github.com:commontk/CTK && \
    cd CTK
    ```

1. If applicable, checkout the commit from which the release will be tagged.

1. List all tags sorted by version:

    ```bash
    git fetch --tags && \
    git tag -l | sort -V
    ```

1. Set the next release tag in the format `YYYY.0M.0D`:

    ```bash
    release_commit=HEAD && \
    release_tag=$(git log  --format=%cs ${release_commit} | head -n 1 | tr "-" ".") && \
    echo "release_tag [${release_tag}]"

    # If creating a patch release, append `.N` with `N >= 1`
    ```

1. Tag the release:

    ```bash
    git tag --sign -m "CTK ${release_tag}" ${release_tag} ${release_commit}
    ```

    _We recommend using a [GPG signing key][gpg-signing-key] to sign the tag._

1. Publish the release tag:

    ```bash
    git push origin ${release_tag}
    ```

1. Create a GitHub release based on the new tag.

[gpg-signing-key]: https://docs.github.com/en/authentication/managing-commit-signature-verification/generating-a-new-gpg-key