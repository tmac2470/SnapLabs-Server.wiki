Welcome to the SnapLabs-Server wiki!

This wiki aims at helping developers understand how to take use of the collection of endpoints.

The base URL is the hostname of deployed server.

The common response structure of the endpoints list is as follows.

    {
      "success": <boolean>,
      "data": <array/object>,
      "message": <string>
    }

The endpoints can be divided into 4 parts:
* [Auth](https://github.com/tmac2470/SnapLabs-Server/wiki/Auth)
* [Profile](https://github.com/tmac2470/SnapLabs-Server/wiki/Profile)
* [Investigation(Experiment)](https://github.com/tmac2470/SnapLabs-Server/wiki/Investigation(Experiment))
* [Result of the experiments](https://github.com/tmac2470/SnapLabs-Server/wiki/Results-of-the-experiments)

Note: a .env template [ [link] ](https://github.com/tmac2470/SnapLabs-Server/wiki/.env-Template) is attached to help developers deploy the server locally.

