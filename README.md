# REST-API-Integration-Framework
A REST integration framework that lets an external monitoring tool create ServiceNow incidents and lets ServiceNow send updates back. An authenticated inbound API validates input, returns suitable status codes and creates only one incident per external ID. Outbound calls go through a REST Message, and failures are logged without exposing secrets.
