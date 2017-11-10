You can also create Docker applications easily in the Discovery Environment.
This way you won't need to worry about writing a wrapper script or working with command line.

> <bold>WARNING</bold>
> Creating an application this way *currently* your application will run on the US system. You'll be able to select options for this soon.

First of all you need to have a tool available for your application. A tool is a docker image (see [[ Docker ]] ) for more conformations). After opening your <code>Apps</code> windows in the DE, check if the tool you need is already available. Click <code>manage tools</code> on the top menu, if you can;t find what you need you can <code>add tool</code> or <code>require tool</code>.
The guide at [[ Docker ]] can help you create a Docker image if you need to.
An <code>entrypoint</code> is needed: it can be provided inside the docker image itself, or specified during the <code>add tool</code> action.

NOTE: here you'll be asked to provide a <code>tag</code>. The field is optional, this is the actual tag used to retrieve the Docker image from the registry, so use it (it's not the <code>Version</code> field!). If you misspell it or provide an non existing tag, no error is returned, but your app will fail. Go back and check this step in the troubleshooting.  

Once your tool is available it can be used for one or more applications. In your <code>Apps</code> window, select <code>Apps</code> > <code>create new</code> in the top menu bar. You will be asked what tool to use and will need to create an application graphical interface. The GUI here is pretty intuitive, if you need help, this is a <a href="https://pods.iplantcollaborative.org/wiki/display/DEmanual/Creating+a+New+App+Interface">complete guide</a>. 

The steps described allows you to create a private application, when it's ready and after you tested it you can ask the cyverse team to publish it. 