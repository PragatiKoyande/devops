{job="fluentbit"}
| json
| namespace_name="pp-cbops"
| container_name="reactive-container"
| line_format "{{.message}}"




{job="fluentbit"}
| json
| namespace_name="backend"
| container_name="YOUR_CONTAINER_NAME"
| line_format "{{.message}}"