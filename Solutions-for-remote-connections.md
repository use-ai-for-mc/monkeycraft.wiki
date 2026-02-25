The easiest solution for first and hassle free try is Ngrok, you can create a free account on Ngrok and launch a Ngrok channel directly with "ngrok http 9600".

However, the best solution so far is Cloudflare Tunnel. To use it, you need a domain name, but you can find very cheap domain names in Cloudflare (do check the renewal price). You only need a free Plan for Cloudflare.

Follow the instructions in [Create a tunnel (dashboard)](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel/) to create a tunnel. Publish your application at localhost:9600 as a "Published Application". 

<img width="1524" height="659" alt="image" src="https://github.com/user-attachments/assets/36eea4a5-df4e-4a26-b5cf-33f820f9b218" />

Do not use trycloudflare --- it is very slow.
