Tip: 

For further privacy, or if you have no Public IP, 

You can use [Ngrok](https://ngrok.com/) to make a tunnel to your localhost, and get a random domain available from the Internet. It's as simple as `ngrok http 18888`, which make http://localhost:18888 tunnel to and exposed at the random domain, whose name get changes every time you run `ngrok`. You can sign up for a [free ngrok account](https://dashboard.ngrok.com/signup?next=https%3A%2F%2Fdashboard.ngrok.com%2Fget-started%2Fshare-localhost).

> Tip: You may wish to use [Let's Encrypt](https://letsencrypt.org/) in order to generate your free TLS certificate.

