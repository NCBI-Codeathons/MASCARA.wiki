# Purpose
This document describes how to rebuild and push a new version of the Docker image.

# Steps

1. Create [a GitHub issue](https://github.com/NCBI-Codeathons/MASCARA/issues) to document what you plan to change. For the purpose of this example, let's assume the issue is `#42`.
2. Clone the GitHub repository.
    ```
    git clone git@github.com:NCBI-Codeathons/MASCARA.git
    ```
3. Update the files in the `docker/` folder.

    **System-Level Libraries**

    Edit `Dockerfile` to include new system-level libraries, e.g., via `agt-get install`.

    **R Libraries**

    Edit the `r_packages.R` to include new R libraries, using the appropriate sections for CRAN, Bioconductor, or GitHub-based packages.

4. Build a local copy of the Docker image. From the `MASCARA/docker/` folder, run

    ```
    docker build .
    ```
    Note: This can take a long time, e.g., 1-2 hours.

5. Add a name to the image. First, find the appropriate image ID, by checking `docker images`. It should be your most recent one. Then add a name using

    ```
    docker tag <IMAGE ID> mfanlser/mascara
    ```

    You can optionally include a tag (e.g., `bioc3_6_2`) using

    ```
    docker tag <IMAGE ID> mfansler/mascara:bioc3_6_2
    ```

6. Upload the image to Docker Hub (contact @mfansler for write access):

    ```
    docker push mfansler/mascara
    ```

7. Test that the pipeline is functional using this new image. E.g., from the root of the repository (`MASACARA/`), run:

    ```
    snakemake --use-singularity
    ```

    **TODO:** We still need a simplified subset of data to run this on, otherwise, this is going to take a long time!
8. Add, commit, and push changes to `docker/` files to GitHub. Be sure to include the closes directive (e.g., `closes #42` here):

    ```
    git add docker/Dockerfile docker/r_packages.R
    git commit -m "updating docker image; closes #42"
    git push
    ```
