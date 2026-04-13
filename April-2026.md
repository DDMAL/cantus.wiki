= April 2026 =

== Deployment Workflow Documentation ==

This month marked the first time a new lab member (Kyrie Burcheska) worked through the full deployment workflow for Cantus Ultimus on the production server. In doing so, several gaps in the existing documentation were identified and addressed.

=== Infrastructure findings ===

* The production server (<code>dev-cantus-docker-test</code>) is accessible via the SSH alias <code>ddmal.prod.CantusUltimus</code> with a ProxyJump through the lab jumpbox. The hostname is misleading — despite containing "dev", this is the production instance.
* The repository lives at <code>/cantus-ultimus</code>, owned by root. All git and Docker operations must be run as root via <code>sudo -i</code>.
* The remote is configured over HTTPS. Pushing from the server directly is not the intended workflow — changes should be merged to <code>main</code> on GitHub and pulled down to the server.
* The <code>production-mei-files</code> submodule was found to be uninitialised on the production server. This does not affect general site functionality but will need to be addressed if MEI indexing is required.
* Docker log rotation was never configured on this server. The nginx container log (<code>cantus-nginx-1</code>) had been accumulating since February 2021 and reached 7GB, bringing the root volume to 96% capacity. This blocked Docker image rebuilds. See [[Deployment Incident April 2026]] for details.

=== Documentation added ===

* A new internal wiki page covering the full deployment workflow has been created, including SSH access, the git pull process, Docker Compose operations, and common troubleshooting scenarios. [link to internal wiki page]
* This incident surfaced that <code>DJANGO_SECRET_KEY</code> was absent from the production <code>.env</code> file and appears never to have been set. The 2021 dev journal note indicating the key was "generated when creating the container" does not reflect the current codebase, which reads the key strictly from the environment variable with no fallback. The key should be stored in the lab password manager and added to the <code>.env</code> file on all instances.

=== Outstanding items ===

* Docker log rotation should be configured on the production and staging servers to prevent recurrence of the disk space issue.
* The <code>DJANGO_SECRET_KEY</code> should be documented in the lab password manager and added to the <code>.env</code> file on all instances.
* The <code>production-mei-files</code> submodule should be initialised on the production server if MEI indexing is needed.
* The root volume (20GB) is undersized for a server that performs Docker image builds. This should be flagged to the sysadmin for review.

See also: [[Deployment Incident April 2026]]