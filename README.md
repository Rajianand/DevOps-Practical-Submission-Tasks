WHAT I DID 
* CREATED A KUBERNETES CONFIGMAP TO HTML PAGE
* CREATED A NGNIX POD USING THE MANIFEST
* MOUNTED CONFIGMAP INTO THE NGINX CONTAINER
* CONFIGURES AN HTTP READINESS PROBE TO CHECK THE APPLICATION WAS READY TO SERVER

HOW I VERIFIED THE RESULT
*  kubectl apply -f configmap.yaml to create the ConfigMap
*  kubectl apply -f nginx-pod.yaml to create the Nginx Pod
*  kubectl get pods to verify that the Pod was running and ready
*  curl to verify that the custom HTML page was displayed successfull

EVIDENCE SCREENSHOT 
* configmap-created.png – ConfigMap creation
* nginx-pod-ready.png – Nginx Pod running and ready
* port forwarding- Shows port forwarding
* custom-html-output.png – Custom HTML page output

 FILES SUBMITTED
 * configmap.yaml
 * nginx-pod.yaml 
