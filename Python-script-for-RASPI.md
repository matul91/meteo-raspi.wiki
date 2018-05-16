# Python script for RASPI
This python script is for RASPI. This script sends values from weather station to website on API point. 

`import requests`
`import json`

`web = 'http://meteostanice.test'`
`username = 'lukas@osu.cz'`
`password = 'secret'`

`# change this value `
`windValue = '6';`
`windDirection = 'DE';`
`temperatureValue = '6';`
`pressureValue = '6';`

`url = 'http://meteostanice.test/oauth/token'`
`data = {`
        `'client_id': '2', `
        `'client_secret': 'NkZkadza0Irb1vJFLs1Oqpf1nzPelHey7Vzx3Vz5', `
        `'grant_type': 'password', `
        `'username': username, `
        `'password': password`
       `}`
`r = requests.post(url, data=data)`
`response = json.loads(r.text)`
`access_token = response["access_token"]`

`url = web + '/winds/add'`
`data = {'windValue': windValue, 'windDirection': windDirection}`
`wind = requests.post(url, data=data, headers={'Authorization': 'Bearer ' + access_token})`

`url = web + '/temperatures/add'`
`data = {'temperatureValue': temperatureValue}`
`temperature = requests.post(url, data=data, headers={'Authorization': 'Bearer ' + access_token})`

`url = web + '/pressures/add'`
`data = {'pressureValue': pressureValue}`
`temperature = requests.post(url, data=data, headers={'Authorization': 'Bearer ' + access_token})`