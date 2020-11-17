Using the scripts provided at the TIBCO BusinessEvents GitHub repository, you can containerize and run a TIBCO BusinessEvents application by using Docker.

Docker provides a way to run applications securely isolated in a container, packaged with all its dependencies and libraries. Your application can run in any environment as all the dependencies are already present in the image of the application. For details about Docker, see [Docker Documentation](https://docs.docker.com/).

A TIBCO BusinessEvents application comprises a common TIBCO BusinessEvents runtime and project \(application\) specific TIBCO BusinessEvents code running inside the TIBCO BusinessEvents runtime. Thus to containerize a TIBCO BusinessEvents application, TIBCO BusinessEvents software archive and application archive are included in the Docker image.

## Docker Scripts with BusinessEvents

TIBCO BusinessEvents provides the 'build_image' script for building images of TIBCO BusinessEvents application and its components at `BE_HOME\cloud\docker`.Use the '--image-type' as below for the respective images:

-   `app` - To build the Docker image for your TIBCO BusinessEvents application.
-   `s2ibuilder` - To build the S2i Docker image for your TIBCO BusinessEvents application.
-   `rms` - To build the Docker image for RMS.
-   `teagent` - To build the Docker image for TIBCO BusinessEvents Enterprise Administrator Agent.

These scripts use the platform-specific Dockerfiles bundled with TIBCO BusinessEvents at BE_HOME\cloud\docker\bin. For details about Dockerfiles provided with TIBCO BusinessEvents, see [Dockerfile for TIBCO BusinessEvents](Dockerfile%20for%20TIBCO%20BusinessEvents).

## Docker `build_app` Command argument description

|Argument|Required/Optional|Description|
|--------|-----------------|-----------|
|`-i/--image-type`|Required|Type of the image to build ("app" or "rms" or "teagent" or "s2ibuilder")|
|`-s/--source` \(*For the Docker image based on software installers*\)|Required|The location where installers for TIBCO BusinessEvents, TIBCO BusinessEvents add-ons \(optional\), see the `Optional Software Requirements` section in *TIBCO BusinessEvents Installation Guide* at [TIBCO BusinessEvents Documentation](https://docs.tibco.com/products/tibco-businessevents-enterprise-edition). This option is available for scripts that are run from BE_HOME/cloud/docker/bin.|
|`-s/--source` \(*For the Docker image based on the existing TIBCO BusinessEvents installation*\)|Optional|Specify TIBCO BusinessEvents installation \(BE_HOME\) location. This is optional if the script runs from its default location \(BE_HOME/cloud/docker\).|
|`-a/--app-location`|Required for --image-type=app,Optional for --image-type=rms|The location where the application CDD file, enterprise archive \(EAR\) file, and external JAR files are stored.|
|`-t/--tag`|Optional|Name that you want to assign to application Docker image. Optionally, you can provide the version number for the Docker image. Use the following naming convention for the application Docker image:```<image-name>:[version-number]```. For example, `fdc:1.0`.|
|`--gv-providers`|Optional|Name of GV provider to be included in the image ("consul" or "http" or "custom") Note: This flag is ignored if --image-type is "teagent"|
|`-d/--dockerfile`|Optional|The custom Dockerfile used for generating image. You can use your own Dockerfile or you can edit and use the Dockerfile provided with the TIBCO BusinessEvents installation. If you have placed the Dockerfile at a location other than the default location, provide the path of the Dockerfile. If not specified, the script uses the default bundled Dockerfile. For the list of default Dockerfiles associated with the scripts that are provided with TIBCO BusinessEvents, see [Dockerfile for TIBCO BusinessEvents](Dockerfile%20for%20TIBCO%20BusinessEvents).|
|`--disable-tests`|Optional|Disables docker unit tests on created image (applicable only for "app" and "s2ibuilder" image types)|
|`-h/--help`|Optional|Displays help for the script file.|

## Containerizing TIBCO BusinessEvents Application and Components

To deploy and run different TIBCO BusinessEvents components in Docker, see the following topics:

-   [Containerizing TIBCO BusinessEvents Application in Docker](Containerizing%20TIBCO%20BusinessEvents%20Application%20in%20Docker)
-   [Containerizing RMS by Using Docker](Containerizing-RMS-by-Using-Docker)
-   [Building TIBCO BusinessEvents Enterprise Administrator Agent Docker Image](Building%20TIBCO%20BusinessEvents%20Enterprise%20Administrator%20Agent%20Docker%20Image)

