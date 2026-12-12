# Netflix runs on AWS. So where does the video come from?

**Question.** Netflix runs on AWS. Does the video you watch stream from AWS?

![Netflix control plane on AWS, video from Open Connect](../images/netflix-on-aws.jpg)

**Answer.** Mostly no. Everything before you press play runs on AWS: sign-in, browsing, search and recommendations. When you press play, the service on AWS picks the best video server for you and tells your app where it is. That server is usually a Netflix **Open Connect** appliance, Netflix's own hardware placed inside internet providers' networks or at exchange points near them. Almost all the video bytes come from there.

**Why it's designed that way.** Small and smart in the cloud, huge and simple at the edge. The cloud side handles the logic that changes often; the edge side moves enormous amounts of data as close to viewers as possible.

Source: Netflix Open Connect overview, openconnect.netflix.com.

Video version: https://www.youtube.com/shorts/y_vTzUbbb50
