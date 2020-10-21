<h1>
<strong>
Welcome to the rms-gateway-service!
</strong>
</h1>

# Notes
Please note that at the time of writing this, the most up-to-date 
development branch is `master`. This may be changed to the dev branch
by the time our application is passed on to the next batch.
```
To deploy this application locally, you will need to first boot:
   config-service
   discovery-service
using mvn spring-boot:run.

Instructions for booting the rms-gateway-service using Git Bash:
   git clone <this repository>
   cd rms-gateway-service
   To run:
      mvn spring-boot:run
```
# Documentation
Auto-generated documentation detailing endpoints as well as the JSON
data required to use them is being generated using swagger.
Currently, development is in progress to access these docs through
the gateway. Booting instructions for swagger are available on rms-documentation-service.

[Next Steps](https://github.com/revature-rms/rms-gateway-service/wiki/Next-Steps)