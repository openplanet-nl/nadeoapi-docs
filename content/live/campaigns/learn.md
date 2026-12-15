---
title: Get Learn campaign
description: Gets Learn campaign.
layout: api

menus:
  main:
    parent: Campaigns

params:
  url: https://live-services.trackmania.nadeo.live
  method: GET
  route: /api/campaign/learn

  audience: NadeoLiveServices
---

**Example request**:

```plain
GET https://live-services.trackmania.nadeo.live/api/campaign/learn
```

**Example response**:

```json
{
  "itemCount": 1,
  "campaignList": [
    {
      "id": 166687,
      "seasonUid": "NLS-MaQdRgl4AG0ma4JkEXAstrU7x52nDJhpTnL",
      "name": "Learn",
      "useCase": 8,
      "clubId": 0,
      "startTimestamp": 1796134922,
      "endTimestamp": 0,
      "rankingSentTimestamp": null,
      "year": -1,
      "week": -1,
      "day": -1,
      "monthYear": -1,
      "month": -1,
      "monthDay": -1,
      "playlist": [
        {
          "id": 2086094,
          "position": 0,
          "mapUid": "lbSrQkBuCdvIg5jzkzRacE79Aci"
        },
        ...
        {
          "id": 2086118,
          "position": 24,
          "mapUid": "B45e664ZFDWfS6BkHoIwSODGt_g"
        }
      ],
      "editionTimestamp": 1796134922,
      "mediaUrl": "",
      "video": false
    }
  ],
  "nextRequestTimestamp": -1,
  "relativeNextRequest": -1
}
```
