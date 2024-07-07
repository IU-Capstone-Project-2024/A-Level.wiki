# API Documentation

## Base URL

The base URL for all API endpoints is `http://(will be added soon):8000`.

## Endpoints

### Endpoint 1: `/document`

Returns a list of documents that are stored in the database

#### Request

- **Method:** `GET`
- **URL:** `https://0.0.0.0:8000/document`
- **Query Parameters:**
  - `offset`: 0-based index of the page you need to get.
  - `length`: The number of documents that you want to get for this page.

#### Response

The list of all documents / 400 Bad request: Must specify either none or both the offset and length

Example response body:
```json
[
    {
        "_id": "668aa0dc9376912f665b80c4",
        "path": "files/86510329f70ba838325767a59ce159c71148d49c3e74568de45136f8ef5b6183",
        "filename": "test1.pdf",
        "tasks": [
            "668aa0db9376912f665b80b7",
            "668aa0db9376912f665b80b8",
            "668aa0db9376912f665b80b9",
            "668aa0db9376912f665b80ba",
            "668aa0db9376912f665b80bb",
            "668aa0db9376912f665b80bc",
            "668aa0dc9376912f665b80bd",
            "668aa0dc9376912f665b80be",
            "668aa0dc9376912f665b80bf",
            "668aa0dc9376912f665b80c0",
            "668aa0dc9376912f665b80c1",
            "668aa0dc9376912f665b80c2",
            "668aa0dc9376912f665b80c3"
        ],
        "img": null,
        "extracts": {
            "A": "Floating hotel to open on the River Thames in London The Good Hotel chain was founded in 2012 as a social enterprise. Its first hotel, built on a large floating platform, was opened in Amsterdam in 2015. In Autumn 2016, the not-for-profit, 148-bedroom floating hotel was relocated to the River Thames. The Good Hotel offers premium hospitality. Its business objectives include giving opportunities to local people who have struggled to find employment and are receiving welfare payments. It recruits and trains local, long-term unemployed people to work in the hotel. The Good Hotel has also opened a 20-room, premium priced, luxury hotel in a former private mansion located in Guatemala, a Central American country south of Mexico. The business has plans for eight further hotels around the world by 2020.",
            "B": "Is being Britain’s nicest jeweller great for business? Beaverbrooks, the jewellers, has featured in the Sunday Times ‘Best Companies to Work For’ list every year for over a decade. Chairman Mark Adlestone said: “We are a company that cares and we believe in consultation with our employees.” When Anna Blackburn started as CEO at Beaverbrooks, it had a centralised organisational structure with a narrow span of control. Anna found that branch managers were not dealing with issues in-store and she wanted to change that. To give branch managers more control, Anna made the business more decentralised. Mark Adlestone admits that jewellery is a tough market: “We have done well on diamonds, Swiss watches and our own brand silver jewellery, but we have struggled on gold and other branded jewellery.”",
            "C": "Tailor-made food for your dog Tails.com realised that a single generic dog food couldn’t possibly give every size, age, gender and breed of dog the best combination of nutrients for their health. Tails.com is on a mission to ‘change the world of pet food for good’ by providing dogs across the UK with food individually tailored to their nutritional needs. Tails.com was started in 2014. It struggled to establish itself as a reliable brand, whilst trying to change traditional dog food buying habits. Two big companies dominate the UK dog food market. Mars Masterfoods has 45% market share with brands including Pedigree and Cesar. Nestlé Purina Pet Care has 32% market share with brands including Bakers Complete and Purina. In 2016 Tails.com sent out over 65,000 monthly packages of tailor-made dog food to regular customers who were thrilled with the positive changes they saw in their dogs. The business has big aspirations, with a goal of reaching a sales target of £30m by 2020."
        }
    }
]

```


### Endpoint 2: `/document/upload`

Uploads the document to the application's database

#### Request

- **Method:** `POST`
- **URL:** `https://0.0.0.0:8000/document/upload`
- **Form-data parameters:**
  - `uploaded_file`: an exam pdf

#### Response

The response is the created document

Example response body:
```json
{
        "_id": "668aa0df9376912f665b80f4",
        "path": "files/1fd35244eb031d1c32c4808c8bbb9817125b9483b696e9816afd91a3c1c4c046",
        "filename": "test5.pdf",
        "tasks": [
            "668aa0de9376912f665b80e9",
            "668aa0de9376912f665b80ea",
            "668aa0de9376912f665b80eb",
            "668aa0de9376912f665b80ec",
            "668aa0de9376912f665b80ed",
            "668aa0de9376912f665b80ee",
            "668aa0de9376912f665b80ef",
            "668aa0de9376912f665b80f0",
            "668aa0de9376912f665b80f1",
            "668aa0de9376912f665b80f2",
            "668aa0de9376912f665b80f3"
        ],
        "img": null,
        "extracts": {
            "A": "About Samsung South Korean business, Samsung was founded in 1938. It designs and manufactures products including televisions, cell phones, tablets and digital products. In 2017, it spent $15bn on research and development of innovative products. With more than a 20% market share of television sales in 2018, Samsung remained ahead of its competitors Sony, LG and Toshiba. It kept its top ranking for television sales for the twelfth consecutive year. In 2018, Samsung’s new cell phone, the Galaxy Note 9, went on sale. The cell phone was launched at a New York press conference. On the day of the press conference, the cell phone was advertised in major cities around the world. The worldwide advertising detailed the innovative features of this new cell phone. Samsung has set growth targets for 2020. These targets include annual sales of $400bn and to become one of the top five most valuable global brands. Samsung’s new products • A smartwatch with innovative technology that recognises its owner by the pattern of veins on their wrist. • The launch of Relumino, an application that will help people with poor vision to see more clearly when reading or viewing paintings. • The first 360-degree video screen, installed in the basketball arena of the Atlanta Hawks in America. 5 10 15 20 3 Turn over P61838A Source for use with Section B",
            "B": "Lehman’s: Who we are We sell simple, low-tech tools and equipment in a high-tech world. Most of the goods we sell are non-electrical such as wood-powered heaters and oil lamps. We are a family owned business and have operated since 1955. We began by making tools for our local community. We now send our products to over 85 countries. Our success has been built on product differentiation and we are known worldwide for our range of high quality, non-electrical goods. We make products including farm and garden tools, wooden toys for children, household equipment and outdoor furniture. We supply a wide range of tools that are no longer stocked elsewhere. Our mission is to provide a simpler life based on good values and traditions. We have skilled craftsmen who handmake tools for everyday tasks as well as design products and gifts to meet the needs of individual customers. Most of our products are made locally by skilled workers, many of whom have worked at Lehman’s for most of their lives. Many of our suppliers are based within 40 miles of our business in Ohio, America. Our products, such as furniture, oil lamps and tools have been featured in many well-known American Hollywood films, such as The Gangs of New York, Back to the Future and Pirates of the Caribbean. We are able to provide furniture and products for the film-sets that match the historical time periods of the films. Working at Lehman’s As well as a competitive salary, employee benefits include: • Breakfast with the owner; once a year, employees enjoy breakfast at a local restaurant with Lehman’s President • Purchase discount; all employees enjoy a generous price reduction for any products purchased from Lehman’s • Company events; employees are invited to attend various parties and events hosted by Lehman’s • Transportation; travel assistance is provided where required • Paid holiday on birthdays; full-time employees are given a paid day off on their birthday 5 10 15 20 25 30 4 P61838A Sources for use with Section C",
            "C": "Five-Star hotels Shangri-La Hotels, based in Hong Kong, is Asia’s leading luxury hotel group. It has the reputation of being one of the leading hotel groups in the world. Shangri-La Hotels owns over 100 hotels; they can be found in Asia, North America, the Middle East and Europe. New hotels are being built in Australia, Bahrain, Cambodia, Indonesia, Malaysia and Saudi Arabia. Shangri-La Hotels five-star luxury hotels can be recognised by the high standards found in its rooms, food and leisure facilities. The hotels have a reputation for providing a superior service to all guests and this separates them from their competition. The expectations of Shangri-La Hotels’ guests are met through the consistent quality of the service provided. Shangri-La Hotels employees Employees are referred to as family and they all have on-the-job training and guidance to maintain the superior service required of them. This means that all employees, old and new, can deliver the highest standard of service and comfort expected by guests. Shangri-La Hotels currently employs some of the most capable professionals in the industry. Many of its senior employees have been with the group for 20 years or more. This long service has seen those employees moving up the group’s hierarchy.",
            "D": "Training academy for Shangri-La Hotels employees and members of the public The Shangri-La Hotels academy is a training centre for hotel employees from the Shangri-La Hotels. The academy also accepts members of the public who pay a fee of $2,500 to undergo 12 weeks of classroom training. The students learn many aspects of hotel hospitality including hotel management, food and beverage service, laundry and housekeeping duties. “The academy is one of the most important and effective ways to train and prepare our future Shangri-La Hotels managers,” said Mr Angelini, senior manager of Shangri-La Hotels. “We believe the best way to ensure Shangri-La’s unique service is through intensive training. The academy helps to prepare hotel staff for the demanding job roles and creates opportunities for potential employees to join us.’’ Acknowledgements"
        }
    }

```

### Endpoint 3: `/document/number`

Returns the number of documents in the database

#### Request

- **Method:** `GET`
- **URL:** `https://0.0.0.0:8000/document/number`

#### Response

The number of documents as a single integer

Example response body:
```
72
```


### Endpoint 4: `/document/{document_id}`

Returns the requested document

#### Request

- **Method:** `GET`
- **URL:** `https://0.0.0.0:8000/document/{document_id}`

#### Response

Requested Document/ 404 Error not found: Document with this id does not exist

Example response body:
```json
{
        "_id": "668aa0df9376912f665b80f4",
        "path": "files/1fd35244eb031d1c32c4808c8bbb9817125b9483b696e9816afd91a3c1c4c046",
        "filename": "test5.pdf",
        "tasks": [
            "668aa0de9376912f665b80e9",
            "668aa0de9376912f665b80ea",
            "668aa0de9376912f665b80eb",
            "668aa0de9376912f665b80ec",
            "668aa0de9376912f665b80ed",
            "668aa0de9376912f665b80ee",
            "668aa0de9376912f665b80ef",
            "668aa0de9376912f665b80f0",
            "668aa0de9376912f665b80f1",
            "668aa0de9376912f665b80f2",
            "668aa0de9376912f665b80f3"
        ],
        "img": null,
        "extracts": {
            "A": "About Samsung South Korean business, Samsung was founded in 1938. It designs and manufactures products including televisions, cell phones, tablets and digital products. In 2017, it spent $15bn on research and development of innovative products. With more than a 20% market share of television sales in 2018, Samsung remained ahead of its competitors Sony, LG and Toshiba. It kept its top ranking for television sales for the twelfth consecutive year. In 2018, Samsung’s new cell phone, the Galaxy Note 9, went on sale. The cell phone was launched at a New York press conference. On the day of the press conference, the cell phone was advertised in major cities around the world. The worldwide advertising detailed the innovative features of this new cell phone. Samsung has set growth targets for 2020. These targets include annual sales of $400bn and to become one of the top five most valuable global brands. Samsung’s new products • A smartwatch with innovative technology that recognises its owner by the pattern of veins on their wrist. • The launch of Relumino, an application that will help people with poor vision to see more clearly when reading or viewing paintings. • The first 360-degree video screen, installed in the basketball arena of the Atlanta Hawks in America. 5 10 15 20 3 Turn over P61838A Source for use with Section B",
            "B": "Lehman’s: Who we are We sell simple, low-tech tools and equipment in a high-tech world. Most of the goods we sell are non-electrical such as wood-powered heaters and oil lamps. We are a family owned business and have operated since 1955. We began by making tools for our local community. We now send our products to over 85 countries. Our success has been built on product differentiation and we are known worldwide for our range of high quality, non-electrical goods. We make products including farm and garden tools, wooden toys for children, household equipment and outdoor furniture. We supply a wide range of tools that are no longer stocked elsewhere. Our mission is to provide a simpler life based on good values and traditions. We have skilled craftsmen who handmake tools for everyday tasks as well as design products and gifts to meet the needs of individual customers. Most of our products are made locally by skilled workers, many of whom have worked at Lehman’s for most of their lives. Many of our suppliers are based within 40 miles of our business in Ohio, America. Our products, such as furniture, oil lamps and tools have been featured in many well-known American Hollywood films, such as The Gangs of New York, Back to the Future and Pirates of the Caribbean. We are able to provide furniture and products for the film-sets that match the historical time periods of the films. Working at Lehman’s As well as a competitive salary, employee benefits include: • Breakfast with the owner; once a year, employees enjoy breakfast at a local restaurant with Lehman’s President • Purchase discount; all employees enjoy a generous price reduction for any products purchased from Lehman’s • Company events; employees are invited to attend various parties and events hosted by Lehman’s • Transportation; travel assistance is provided where required • Paid holiday on birthdays; full-time employees are given a paid day off on their birthday 5 10 15 20 25 30 4 P61838A Sources for use with Section C",
            "C": "Five-Star hotels Shangri-La Hotels, based in Hong Kong, is Asia’s leading luxury hotel group. It has the reputation of being one of the leading hotel groups in the world. Shangri-La Hotels owns over 100 hotels; they can be found in Asia, North America, the Middle East and Europe. New hotels are being built in Australia, Bahrain, Cambodia, Indonesia, Malaysia and Saudi Arabia. Shangri-La Hotels five-star luxury hotels can be recognised by the high standards found in its rooms, food and leisure facilities. The hotels have a reputation for providing a superior service to all guests and this separates them from their competition. The expectations of Shangri-La Hotels’ guests are met through the consistent quality of the service provided. Shangri-La Hotels employees Employees are referred to as family and they all have on-the-job training and guidance to maintain the superior service required of them. This means that all employees, old and new, can deliver the highest standard of service and comfort expected by guests. Shangri-La Hotels currently employs some of the most capable professionals in the industry. Many of its senior employees have been with the group for 20 years or more. This long service has seen those employees moving up the group’s hierarchy.",
            "D": "Training academy for Shangri-La Hotels employees and members of the public The Shangri-La Hotels academy is a training centre for hotel employees from the Shangri-La Hotels. The academy also accepts members of the public who pay a fee of $2,500 to undergo 12 weeks of classroom training. The students learn many aspects of hotel hospitality including hotel management, food and beverage service, laundry and housekeeping duties. “The academy is one of the most important and effective ways to train and prepare our future Shangri-La Hotels managers,” said Mr Angelini, senior manager of Shangri-La Hotels. “We believe the best way to ensure Shangri-La’s unique service is through intensive training. The academy helps to prepare hotel staff for the demanding job roles and creates opportunities for potential employees to join us.’’ Acknowledgements"
        }
    }

```

### Endpoint 5: `/document/{document_id}`

Deletes the document from the application's database

#### Request

- **Method:** `DELETE`
- **URL:** `https://0.0.0.0:8000/document/{document_id}`

#### Response

The response is the deleted document

Example response body:
```json
{
        "_id": "668aa0df9376912f665b80f4",
        "path": "files/1fd35244eb031d1c32c4808c8bbb9817125b9483b696e9816afd91a3c1c4c046",
        "filename": "test5.pdf",
        "tasks": [
            "668aa0de9376912f665b80e9",
            "668aa0de9376912f665b80ea",
            "668aa0de9376912f665b80eb",
            "668aa0de9376912f665b80ec",
            "668aa0de9376912f665b80ed",
            "668aa0de9376912f665b80ee",
            "668aa0de9376912f665b80ef",
            "668aa0de9376912f665b80f0",
            "668aa0de9376912f665b80f1",
            "668aa0de9376912f665b80f2",
            "668aa0de9376912f665b80f3"
        ],
        "img": null,
        "extracts": {
            "A": "About Samsung South Korean business, Samsung was founded in 1938. It designs and manufactures products including televisions, cell phones, tablets and digital products. In 2017, it spent $15bn on research and development of innovative products. With more than a 20% market share of television sales in 2018, Samsung remained ahead of its competitors Sony, LG and Toshiba. It kept its top ranking for television sales for the twelfth consecutive year. In 2018, Samsung’s new cell phone, the Galaxy Note 9, went on sale. The cell phone was launched at a New York press conference. On the day of the press conference, the cell phone was advertised in major cities around the world. The worldwide advertising detailed the innovative features of this new cell phone. Samsung has set growth targets for 2020. These targets include annual sales of $400bn and to become one of the top five most valuable global brands. Samsung’s new products • A smartwatch with innovative technology that recognises its owner by the pattern of veins on their wrist. • The launch of Relumino, an application that will help people with poor vision to see more clearly when reading or viewing paintings. • The first 360-degree video screen, installed in the basketball arena of the Atlanta Hawks in America. 5 10 15 20 3 Turn over P61838A Source for use with Section B",
            "B": "Lehman’s: Who we are We sell simple, low-tech tools and equipment in a high-tech world. Most of the goods we sell are non-electrical such as wood-powered heaters and oil lamps. We are a family owned business and have operated since 1955. We began by making tools for our local community. We now send our products to over 85 countries. Our success has been built on product differentiation and we are known worldwide for our range of high quality, non-electrical goods. We make products including farm and garden tools, wooden toys for children, household equipment and outdoor furniture. We supply a wide range of tools that are no longer stocked elsewhere. Our mission is to provide a simpler life based on good values and traditions. We have skilled craftsmen who handmake tools for everyday tasks as well as design products and gifts to meet the needs of individual customers. Most of our products are made locally by skilled workers, many of whom have worked at Lehman’s for most of their lives. Many of our suppliers are based within 40 miles of our business in Ohio, America. Our products, such as furniture, oil lamps and tools have been featured in many well-known American Hollywood films, such as The Gangs of New York, Back to the Future and Pirates of the Caribbean. We are able to provide furniture and products for the film-sets that match the historical time periods of the films. Working at Lehman’s As well as a competitive salary, employee benefits include: • Breakfast with the owner; once a year, employees enjoy breakfast at a local restaurant with Lehman’s President • Purchase discount; all employees enjoy a generous price reduction for any products purchased from Lehman’s • Company events; employees are invited to attend various parties and events hosted by Lehman’s • Transportation; travel assistance is provided where required • Paid holiday on birthdays; full-time employees are given a paid day off on their birthday 5 10 15 20 25 30 4 P61838A Sources for use with Section C",
            "C": "Five-Star hotels Shangri-La Hotels, based in Hong Kong, is Asia’s leading luxury hotel group. It has the reputation of being one of the leading hotel groups in the world. Shangri-La Hotels owns over 100 hotels; they can be found in Asia, North America, the Middle East and Europe. New hotels are being built in Australia, Bahrain, Cambodia, Indonesia, Malaysia and Saudi Arabia. Shangri-La Hotels five-star luxury hotels can be recognised by the high standards found in its rooms, food and leisure facilities. The hotels have a reputation for providing a superior service to all guests and this separates them from their competition. The expectations of Shangri-La Hotels’ guests are met through the consistent quality of the service provided. Shangri-La Hotels employees Employees are referred to as family and they all have on-the-job training and guidance to maintain the superior service required of them. This means that all employees, old and new, can deliver the highest standard of service and comfort expected by guests. Shangri-La Hotels currently employs some of the most capable professionals in the industry. Many of its senior employees have been with the group for 20 years or more. This long service has seen those employees moving up the group’s hierarchy.",
            "D": "Training academy for Shangri-La Hotels employees and members of the public The Shangri-La Hotels academy is a training centre for hotel employees from the Shangri-La Hotels. The academy also accepts members of the public who pay a fee of $2,500 to undergo 12 weeks of classroom training. The students learn many aspects of hotel hospitality including hotel management, food and beverage service, laundry and housekeeping duties. “The academy is one of the most important and effective ways to train and prepare our future Shangri-La Hotels managers,” said Mr Angelini, senior manager of Shangri-La Hotels. “We believe the best way to ensure Shangri-La’s unique service is through intensive training. The academy helps to prepare hotel staff for the demanding job roles and creates opportunities for potential employees to join us.’’ Acknowledgements"
        }
    }

```


### Endpoint 6: `/document/{document_id}/img`

Update documents image in the database

#### Request

- **Method:** `POST`
- **URL:** `https://0.0.0.0:8000/document/{document_id}/image`
- **Form-data parameters:**
  - `img`: The source string for react frontend

#### Response

The response is the patched document

Example response body:
```json
{
        "_id": "668aa0df9376912f665b80f4",
        "path": "files/1fd35244eb031d1c32c4808c8bbb9817125b9483b696e9816afd91a3c1c4c046",
        "filename": "test5.pdf",
        "tasks": [
            "668aa0de9376912f665b80e9",
            "668aa0de9376912f665b80ea",
            "668aa0de9376912f665b80eb",
            "668aa0de9376912f665b80ec",
            "668aa0de9376912f665b80ed",
            "668aa0de9376912f665b80ee",
            "668aa0de9376912f665b80ef",
            "668aa0de9376912f665b80f0",
            "668aa0de9376912f665b80f1",
            "668aa0de9376912f665b80f2",
            "668aa0de9376912f665b80f3"
        ],
        "img": data:image/png;base64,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),
        "extracts": {
            "A": "About Samsung South Korean business, Samsung was founded in 1938. It designs and manufactures products including televisions, cell phones, tablets and digital products. In 2017, it spent $15bn on research and development of innovative products. With more than a 20% market share of television sales in 2018, Samsung remained ahead of its competitors Sony, LG and Toshiba. It kept its top ranking for television sales for the twelfth consecutive year. In 2018, Samsung’s new cell phone, the Galaxy Note 9, went on sale. The cell phone was launched at a New York press conference. On the day of the press conference, the cell phone was advertised in major cities around the world. The worldwide advertising detailed the innovative features of this new cell phone. Samsung has set growth targets for 2020. These targets include annual sales of $400bn and to become one of the top five most valuable global brands. Samsung’s new products • A smartwatch with innovative technology that recognises its owner by the pattern of veins on their wrist. • The launch of Relumino, an application that will help people with poor vision to see more clearly when reading or viewing paintings. • The first 360-degree video screen, installed in the basketball arena of the Atlanta Hawks in America. 5 10 15 20 3 Turn over P61838A Source for use with Section B",
            "B": "Lehman’s: Who we are We sell simple, low-tech tools and equipment in a high-tech world. Most of the goods we sell are non-electrical such as wood-powered heaters and oil lamps. We are a family owned business and have operated since 1955. We began by making tools for our local community. We now send our products to over 85 countries. Our success has been built on product differentiation and we are known worldwide for our range of high quality, non-electrical goods. We make products including farm and garden tools, wooden toys for children, household equipment and outdoor furniture. We supply a wide range of tools that are no longer stocked elsewhere. Our mission is to provide a simpler life based on good values and traditions. We have skilled craftsmen who handmake tools for everyday tasks as well as design products and gifts to meet the needs of individual customers. Most of our products are made locally by skilled workers, many of whom have worked at Lehman’s for most of their lives. Many of our suppliers are based within 40 miles of our business in Ohio, America. Our products, such as furniture, oil lamps and tools have been featured in many well-known American Hollywood films, such as The Gangs of New York, Back to the Future and Pirates of the Caribbean. We are able to provide furniture and products for the film-sets that match the historical time periods of the films. Working at Lehman’s As well as a competitive salary, employee benefits include: • Breakfast with the owner; once a year, employees enjoy breakfast at a local restaurant with Lehman’s President • Purchase discount; all employees enjoy a generous price reduction for any products purchased from Lehman’s • Company events; employees are invited to attend various parties and events hosted by Lehman’s • Transportation; travel assistance is provided where required • Paid holiday on birthdays; full-time employees are given a paid day off on their birthday 5 10 15 20 25 30 4 P61838A Sources for use with Section C",
            "C": "Five-Star hotels Shangri-La Hotels, based in Hong Kong, is Asia’s leading luxury hotel group. It has the reputation of being one of the leading hotel groups in the world. Shangri-La Hotels owns over 100 hotels; they can be found in Asia, North America, the Middle East and Europe. New hotels are being built in Australia, Bahrain, Cambodia, Indonesia, Malaysia and Saudi Arabia. Shangri-La Hotels five-star luxury hotels can be recognised by the high standards found in its rooms, food and leisure facilities. The hotels have a reputation for providing a superior service to all guests and this separates them from their competition. The expectations of Shangri-La Hotels’ guests are met through the consistent quality of the service provided. Shangri-La Hotels employees Employees are referred to as family and they all have on-the-job training and guidance to maintain the superior service required of them. This means that all employees, old and new, can deliver the highest standard of service and comfort expected by guests. Shangri-La Hotels currently employs some of the most capable professionals in the industry. Many of its senior employees have been with the group for 20 years or more. This long service has seen those employees moving up the group’s hierarchy.",
            "D": "Training academy for Shangri-La Hotels employees and members of the public The Shangri-La Hotels academy is a training centre for hotel employees from the Shangri-La Hotels. The academy also accepts members of the public who pay a fee of $2,500 to undergo 12 weeks of classroom training. The students learn many aspects of hotel hospitality including hotel management, food and beverage service, laundry and housekeeping duties. “The academy is one of the most important and effective ways to train and prepare our future Shangri-La Hotels managers,” said Mr Angelini, senior manager of Shangri-La Hotels. “We believe the best way to ensure Shangri-La’s unique service is through intensive training. The academy helps to prepare hotel staff for the demanding job roles and creates opportunities for potential employees to join us.’’ Acknowledgements"
        }
    }

```

### Endpoint 7: `/utils`

This endpoint and all the other under this route are made for website's utility purposes
Returns available years and marks for filter options on the fronted

#### Request

- **Method:** `GET`
- **URL:** `https://0.0.0.0:8000/utils`

#### Response

An object with fields years, and marks. Years and marks are also objects, where keys are the available options, and values - number of questions corresponding to this category

Example response body:
```json

{
    "_id": "668aa8723224d0b12a41aef9",
    "years": {
        "2019": 34,
        "2020": 22,
        "2021": 11
    },
    "marks": {
        "2": 15,
        "4": 16,
        "8": 14,
        "10": 14,
        "20": 7,
        "6": 12
    }
}

```

### Endpoint 8: `/utils/topicEnum`

Returns list of topics

#### Request

- **Method:** `GET`
- **URL:** `https://0.0.0.0:8000/utils/topicEnum`

#### Response

A list of topics. The index in the list corresponds to the integer returned by the model, and stored in the topic field of the question

Example response body:
```json

{
    "names": [
        "ENTREPRENEURS_AND_LEADERS",
        "MANAGING_PEOPLE",
        "MARKET",
        "MARKETING_MIX_AND_STRATEGY",
        "MEETING_CUSTOMER_NEED"
    ]
}

```


### Endpoint 8: `/utils/exam`

Returns generated exam variant

#### Request

- **Method:** `POST`
- **URL:** `https://0.0.0.0:8000/utils/exam`

#### Response

A list of questions by sections (like in original exam). Followed by the list of passages that might be need for the questions

Example response body:
```json

{
    "section A": [
        {
            "_id": "668aa8773224d0b12a41af4d",
            "content": "Assess the extent to which product is the most important element of the marketing mix for on‑demand delivery businesses in Turkey.",
            "topic": null,
            "verified": null,
            "marks": 10,
            "year": null,
            "document_id": "668aa8783224d0b12a41af4f",
            "page": 10
        },
        {
            "_id": "668aa8763224d0b12a41af34",
            "content": "Discuss the importance of function to Lehman’s when considering the design mix for new products.",
            "topic": null,
            "verified": null,
            "marks": 8,
            "year": 2020,
            "document_id": "668aa8763224d0b12a41af37",
            "page": 9
        },
        {
            "_id": "668aa8773224d0b12a41af3d",
            "content": "Define the term ‘product innovation’. (Extract D, line 5)",
            "topic": null,
            "verified": null,
            "marks": 2,
            "year": 2021,
            "document_id": "668aa8773224d0b12a41af43",
            "page": 7
        },
        {
            "_id": "668aa8763224d0b12a41af31",
            "content": "Define the term ‘product differentiation’. (Extract B, line 6)",
            "topic": null,
            "verified": null,
            "marks": 2,
            "year": 2020,
            "document_id": "668aa8763224d0b12a41af37",
            "page": 7
        },
        {
            "_id": "668aa8733224d0b12a41aefc",
            "content": "Explain how The Good Hotel’s social objectives could lead to an increase in added value.",
            "topic": null,
            "verified": null,
            "marks": 4,
            "year": 2019,
            "document_id": "668aa8733224d0b12a41af07",
            "page": 4
        },
        {
            "_id": "668aa8743224d0b12a41af09",
            "content": "Using the data, calculate the income elasticity of demand (YED) for Primark in 2016. You are advised to show your working.",
            "topic": 2,
            "verified": null,
            "marks": 4,
            "year": 2019,
            "document_id": "668aa8743224d0b12a41af13",
            "page": 2
        }
    ],
    "section B": [
        {
            "_id": "668aa8773224d0b12a41af3c",
            "content": "Assess the advantages of a paternalistic style of leadership for a business such as the Alibaba Group.",
            "topic": null,
            "verified": null,
            "marks": 10,
            "year": 2021,
            "document_id": "668aa8773224d0b12a41af43",
            "page": 5
        },
        {
            "_id": "668aa8733224d0b12a41af04",
            "content": "Assess two factors that could affect the supply of Beaverbrooks’ silver jewellery.",
            "topic": null,
            "verified": null,
            "marks": 8,
            "year": 2019,
            "document_id": "668aa8733224d0b12a41af07",
            "page": 14
        },
        {
            "_id": "668aa8773224d0b12a41af44",
            "content": "Define the term ‘demand’. (Extract A, line 4)",
            "topic": null,
            "verified": null,
            "marks": 2,
            "year": null,
            "document_id": "668aa8783224d0b12a41af4f",
            "page": 2
        },
        {
            "_id": "668aa8733224d0b12a41aefa",
            "content": "1 What is meant by social enterprise?",
            "topic": null,
            "verified": null,
            "marks": 2,
            "year": 2019,
            "document_id": "668aa8733224d0b12a41af07",
            "page": 3
        },
        {
            "_id": "668aa8773224d0b12a41af3a",
            "content": "Analyse two factors that may have increased demand for the Alibaba Group.",
            "topic": null,
            "verified": null,
            "marks": 6,
            "year": 2021,
            "document_id": "668aa8773224d0b12a41af43",
            "page": 3
        },
        {
            "_id": "668aa8753224d0b12a41af20",
            "content": "Define the term ‘uncertainty’. (Extract B, line 8)",
            "topic": null,
            "verified": null,
            "marks": 2,
            "year": 2020,
            "document_id": "668aa8763224d0b12a41af2b",
            "page": 2
        }
    ],
    "section C": {
        "_id": "668aa8753224d0b12a41af2a",
        "content": "Nestlé provides a flexible working environment. Evaluate the extent to which a flexible workforce may benefit Nestlé.",
        "topic": null,
        "verified": null,
        "marks": 20,
        "year": 2020,
        "document_id": "668aa8763224d0b12a41af2b",
        "page": 12
    },
    "Extracts": [
        {
            "idx": "668aa8733224d0b12a41af07",
            "extracts": {
                "A": "Floating hotel to open on the River Thames in London The Good Hotel chain was founded in 2012 as a social enterprise. Its first hotel, built on a large floating platform, was opened in Amsterdam in 2015. In Autumn 2016, the not-for-profit, 148-bedroom floating hotel was relocated to the River Thames. The Good Hotel offers premium hospitality. Its business objectives include giving opportunities to local people who have struggled to find employment and are receiving welfare payments. It recruits and trains local, long-term unemployed people to work in the hotel. The Good Hotel has also opened a 20-room, premium priced, luxury hotel in a former private mansion located in Guatemala, a Central American country south of Mexico. The business has plans for eight further hotels around the world by 2020.",
                "B": "Is being Britain’s nicest jeweller great for business? Beaverbrooks, the jewellers, has featured in the Sunday Times ‘Best Companies to Work For’ list every year for over a decade. Chairman Mark Adlestone said: “We are a company that cares and we believe in consultation with our employees.” When Anna Blackburn started as CEO at Beaverbrooks, it had a centralised organisational structure with a narrow span of control. Anna found that branch managers were not dealing with issues in-store and she wanted to change that. To give branch managers more control, Anna made the business more decentralised. Mark Adlestone admits that jewellery is a tough market: “We have done well on diamonds, Swiss watches and our own brand silver jewellery, but we have struggled on gold and other branded jewellery.”",
                "C": "Tailor-made food for your dog Tails.com realised that a single generic dog food couldn’t possibly give every size, age, gender and breed of dog the best combination of nutrients for their health. Tails.com is on a mission to ‘change the world of pet food for good’ by providing dogs across the UK with food individually tailored to their nutritional needs. Tails.com was started in 2014. It struggled to establish itself as a reliable brand, whilst trying to change traditional dog food buying habits. Two big companies dominate the UK dog food market. Mars Masterfoods has 45% market share with brands including Pedigree and Cesar. Nestlé Purina Pet Care has 32% market share with brands including Bakers Complete and Purina. In 2016 Tails.com sent out over 65,000 monthly packages of tailor-made dog food to regular customers who were thrilled with the positive changes they saw in their dogs. The business has big aspirations, with a goal of reaching a sales target of £30m by 2020."
            }
        },
        {
            "idx": "668aa8743224d0b12a41af13",
            "extracts": {
                "A": "Growth of clothing retailer Primark Primark has a 6.9% share of the UK clothing market by value, compared with Next at 7.1%. Marks & Spencer remains the UK’s biggest clothing retailer with an 8.1% share. Primark is predicted to overtake Next to become the UK’s second biggest clothing retailer. Low prices have helped increase market share for Primark even though it does not sell online, which is the source of most sales growth in the clothing sector. Sales for Primark have increased each year except for 2016 when there was a slight fall. Primark offer a wide product portfolio including clothing for women, men and children as well as household goods and beauty products. New products are delivered to the shops every week to keep up with the latest trends and fashions. Primark have grown because it sells up to date fashion at low prices, and it also sells in large quantities in the UK, US and Europe. Primark’s social media following is increasing rapidly as it has become common for young people to view clothing on their cell phones before going into shops.",
                "B": "Ethical sourcing at Primark Primark do not own any factories but buy clothing from suppliers in 31 countries. In the past Primark has faced a lot of criticism about the working conditions and safety in the factories that produce its clothing. Ethical sourcing continues to be a much-discussed topic as there is increased awareness about how clothes are made. Primark’s new ethical policy aims to ensure that all factories supplying the clothing meet Primark’s Code of Conduct, which states, amongst other things, that child labour should not be used and working conditions should be safe. Primark have a team of over 100 people who are responsible for ethical sourcing. Suppliers to the company are subject to a series of spot checks and audits to ensure continued compliance with Primark’s Code of Conduct.",
                "C": "Hello we are Innocent – Our story We are three entrepreneurs who met at university and formed Innocent after test marketing our first drink at a music festival. We are now Europe’s best-selling smoothie business and continue to develop new and healthy products. Our purpose is to make natural, delicious and healthy drinks that help people live well. Innocent smoothie drinks contain the finest fruit we can find, we do not add sugar or anything else. We make tasty, healthy and convenient products to help people have more fruit and vegetables in their diet. Our products include: • Smoothies and juices made entirely from fruit and vegetables • Drinks and snacks for children • Lunch pots that provide three portions of vegetables in every pot • Coconut water, which is natural and fat free • The first smoothie made from 100% British fruit. Our product trials and test marketing • We sold our first smoothies from a stall at a music festival in London. We put up a big sign asking people if they thought we should give up our jobs to make smoothies, and put a box saying ‘Yes’ and a box saying ‘No’ in front of the stall. Then we got people to vote by putting their empty bottles into the boxes marked ‘Yes’ or ‘No’. At the end of the weekend, the ‘Yes’ box was full, so we gave up our jobs to start Innocent. • We agreed a contract with a UK supermarket to sell our smoothies in 10 of their shops before launching on a larger scale. • We regularly visit schools close to our offices and ask the children to taste and give feedback on new products that we are developing for our younger consumers.",
                "D": "IKEA – Facts and figures • We are now the world’s largest furniture retailer, we have 403 shops in 49 countries. • We sell products for every room in the house including the bathroom, bedroom and living room, as well as garden products. There are 9,500 products across the IKEA range and every year we update our range, launching approximately 2,500 new products. • We have over 190,000 employees worldwide who are involved in the selling, designing, distribution and management of our products and shops. Working at IKEA We work hard, but we have fun doing it. Every year many new IKEA shops open around the world. We are always looking to recruit people who share our positive attitude and values, and who can contribute to our expansion plans. We believe people’s values and enthusiasm are more important than skills and experience when recruiting for our business. We believe a great workplace is about having a fun and inspiring working environment. At IKEA we are looking for employees who have the desire to learn and develop personally and professionally along with our business. The IKEA values help us to run our business, solve problems, and make clever and creative decisions together. We encourage employees to question the way we operate and offer their opinions. This way, they can help us change the business for the better."
            }
        },
        {
            "idx": "668aa8773224d0b12a41af43",
            "extracts": {
                "A": "Alibaba Group The Alibaba Group was established in 1999. The business was inspired and led by entrepreneur Jack Ma, a former English teacher from China. Jack Ma and 17 other people invested in the business. From the beginning, the business focused on using technology to enable small businesses to grow and compete more effectively in the global economy. Its mission is ‘to make it easy to do business anywhere’. Jack Ma is now a billionaire. The Alibaba Group’s first website allowed small Chinese exporters and entrepreneurs to sell internationally. The Alibaba Group has grown into a global leader in online and mobile commerce. It is a world recognised brand and the fastest growing e‑commerce business, employing thousands of people. The Alibaba Group has expanded and now has many websites. Its three main websites are Alibaba, Taobao and Tmall. Alibaba is for business-to-business sales (B2B). Taobao is consumer‑to‑consumer sales (C2C), similar to eBay, though it does not charge a selling fee like competitors such as eBay. Tmall is for business-to-consumer sales (B2C), similar to Amazon. Transactions on its websites totalled $248 bn in 2018, which was more than eBay and Amazon combined. The Alibaba Group has a programme called the ‘Tech For Change Initiative’ that aims to support female education through free online training and free access to computing resources. It aims to help one million women become computer developers by 2030. The Alibaba Group donates funding for healthcare for the underprivileged and for wildlife protection.",
                "B": "Leadership of Jack Ma Jack Ma, a Chinese entrepreneur and founder of the Alibaba Group, built a large team around him that trust his decision making. He is known for his paternalistic style of leadership. He believes in taking responsibility for the actions of the group. In an interview, Jack Ma mentioned how his paternalistic leadership helped him to succeed. He said he gave his team the confidence to follow his commands as he took the responsibility for anything that went wrong. He also said that his job is to make sure his team is happy, because when the team is happy, they can make customers happy. 5 10 15 20 5 3 Turn over P66158A Sources for use with Section B",
                "C": "Competition in the Entertainment Industry The games console market is dominated by three businesses; Sony, Microsoft and Nintendo. For many years Sony’s PlayStation console dominated the market. However, Nintendo regained its leadership position for the first time since 2009 with the sales of its new game console, the Switch. In 2019, Nintendo sold 17.3 million Switch consoles, Sony sold 17.1 million PlayStation consoles, and Microsoft remained in third place, selling 10 million Xbox consoles.",
                "D": "Nintendo’s Goal: Bringing Smiles to People’s Faces Nintendo was founded in 1899 in Japan. It produced traditional Japanese playing cards. In 1970, Nintendo started the development of games consoles and video games. The entertainment market is dynamic, and Nintendo’s goal is to create fun experiences through product innovation. Nintendo has sold more than 4.7 billion video games and more than 750 million game console units. This is because of the iconic characters it has created, including Super Mario, Donkey Kong, and Pokémon. Its most successful games consoles included Game Boy and the Wii. The Game Boy became the first handheld console to sell in large numbers but is no longer manufactured and the Wii has declining sales. In 2018, the Nintendo Switch was launched, which allows users to enjoy games anytime, anywhere, with anyone.",
                "E": "Organisational changes at Nintendo Nintendo recently made changes to its organisation that positively impacted on the business. Nintendo merged its two game development divisions, which were previously separate. One division had focused on consoles used in the home like the Wii while the other created games for handheld devices like the 3DS. Combining the two divisions aimed to speed up the development of products and allow Nintendo’s creative teams to share ideas and technology. The use of a matrix organisation has proved to be a good move given the nature of the Switch, which is both a handheld device and a home console. This differentiates it from other games consoles in the market. The main benefit of the reorganisation is that it allows Nintendo to be more flexible with how it uses its game developers and other employees. 5 5 10 5 10 4 P66158A Source for use with Section C",
                "F": "Hongkong and Shanghai Banking Corporation (HSBC) In 1865, HSBC was started in Hong Kong, helping to finance trade between Europe and Asia. HSBC is now one of the world’s largest banking and financial services organisations with more than 40 million customers in 64 countries. Motivating university graduates at HSBC HSBC believes teamwork allows ordinary people to achieve extraordinary things. It wants employees to feel empowered, and proud of working for the business. Employees are involved in training programmes, consultation events and team working. HSBC gives its university graduates the skills they need to allow them to make important decisions in the risky financial markets. Graduates are encouraged to undergo a job rotation programme and spend time working in banks around the world during the first three years of their employment. A wide selection of online courses is available to graduates including team management, leadership, and IT skills. All new employees have access to a wide range of development opportunities, including on‑the‑job coaching and mentoring as well as instructor‑led workshops and online‑learning. Online learning is encouraged as it enables people to study at their own pace and at a time that suits them. This is especially important for employees who choose to work flexibly or remotely. In a recent employee survey 49% said they work on a flexible basis. As part of its aim to help achieve a healthy work‑life balance, HSBC offers its employees the opportunity to take a sabbatical, which is time off work to travel or pursue an interest. Andy Russell, a communications manager for the bank, took six months off to travel the world, and gained a fresh perspective on his career in the process. Acknowledgements"
            }
        },
        {
            "idx": "668aa8763224d0b12a41af2b",
            "extracts": {
                "A": "Fresh food from small farms Farmhopping is an online retailing service, started by Rossi Mitova, which lets small farms in Bulgaria sell their products directly to customers. Rossi started the business when a local farmer, who was struggling with rising farming costs and competition from larger farms, asked her for help. Farmhopping is now a successful business that employs 15 people and allows people to shop online for fresh food from more than 100 small farms across Bulgaria. The online service enables the farmers to get a fair price for their produce and reduces the need to sell to intermediaries such as wholesalers and supermarkets. Farmers pay a fee to Farmhopping for using the website. To sell on the Farmhopping website, farmers must share the same social objectives as Farmhopping. Farmers must support environmentally friendly farming methods such as not using chemicals and pesticides, ensuring fair treatment of farm animals and respecting the landscape and wildlife. Food sold on the website must be fresh, natural and organic and packaged using recyclable materials. In 2017, Rossi Mitova, was recognised as one of the top 100 women entrepreneurs and Forbes magazine included her in its social entrepreneurship awards.",
                "B": "About Rossi Mitova Rossi has always been inspired by challenging what she saw and taking action. When she was asked to help save the small farm in Bulgaria that was struggling to survive, it gave Rossi a perfect opportunity to combine her biggest passions, which were nature, food and business. Rossi worked hard to create the Farmhopping website and convince farmers to use her online service. In an interview Rossi said ‘’The most challenging parts of starting the business were learning to deal with the uncertainty and to be a good leader. I have worked hard at selecting the right team and motivating them while ensuring we are true to the social objectives of Farmhopping. I have made many mistakes on the way but learn from my mistakes. I always listen to the feedback from others and work hard on continually improving the business. The one thing I am most proud of is that I never give up despite the many setbacks and challenges I have faced in business’’.",
                "C": "About Skechers Skechers is a global footwear company that designs and develops shoes for men, women and children. It sells its products online and in more than 2,700 shops in 170 countries through its established distribution channels. The annual sales revenue of the business increased from $3.52bn in 2016 to $4.16bn in 2017. Skechers marketing department uses both primary and secondary market research. Focus groups and interviews are used during the design stage to collect opinions on new shoes before they are launched onto the market. Focus groups are also used to gain feedback on the performance and comfort of existing styles of shoes. Since 1992 when it launched its first shoe, the company has diversified into several new lines, targeting different market segments and different activities. The range is updated regularly and includes shoes for walking, work and casual wear. The portfolio includes 3,000 different styles of footwear for all ages that offer quality and comfort. Its best-selling shoe is the Go-Walk brand, sold globally. More recently the company has designed and sold shoes for athletes and is now competing with companies such as Nike and Adidas. Organisation of Skechers Although Skechers has offices and shops globally it has maintained a centralised organisational structure. At the corporate headquarters in California, USA, Skechers research, design, and develop the shoes as well as controlling global marketing campaigns and operations. Offices based in South America, Europe and Asia oversee the regional operations. David Weinberg is the Chief Operating Officer (COO) based in the USA head office. He is responsible for the day-to-day operations. These include planning Skechers policies and objectives and developing financial and distribution strategies to expand the business.",
                "D": "About Nestlé Nestlé is the world’s largest food and drinks company, founded in 1866 by Henri Nestlé. Its global competitors include Unilever, Kraft Heinz, Danone and Mars. In 2017 Nestlé: • Had more than 2,000 brands in its portfolio • Sold goods in 189 countries around the world • Operated 413 factories in 85 countries • Achieved sales of 90bn Swiss francs.",
                "E": "Flexible working at Nestlé Nestlé employs more than 328,000 workers in offices and factories around the world. Workers are key to the success of the business and Nestlé aim to promote a good culture and a healthy lifestyle inside and outside of work. In many of the countries where it operates, Nestlé provide a flexible working environment. This means employees and managers can agree on when, where and how employees work, so they can better balance personal needs and business requirements. For many people getting the balance between work and home is difficult and to help manage a good work-life balance, Nestlé has introduced several measures to support its workers. These measures include: • allowing people to work flexible hours instead of fixed start and finish times • offering part-time, job-sharing and zero-hours contracts • allowing people to work from home • creating a dog-friendly office at some workplaces. 5"
            }
        },
        {
            "idx": "668aa8763224d0b12a41af37",
            "extracts": {
                "A": "About Samsung South Korean business, Samsung was founded in 1938. It designs and manufactures products including televisions, cell phones, tablets and digital products. In 2017, it spent $15bn on research and development of innovative products. With more than a 20% market share of television sales in 2018, Samsung remained ahead of its competitors Sony, LG and Toshiba. It kept its top ranking for television sales for the twelfth consecutive year. In 2018, Samsung’s new cell phone, the Galaxy Note 9, went on sale. The cell phone was launched at a New York press conference. On the day of the press conference, the cell phone was advertised in major cities around the world. The worldwide advertising detailed the innovative features of this new cell phone. Samsung has set growth targets for 2020. These targets include annual sales of $400bn and to become one of the top five most valuable global brands. Samsung’s new products • A smartwatch with innovative technology that recognises its owner by the pattern of veins on their wrist. • The launch of Relumino, an application that will help people with poor vision to see more clearly when reading or viewing paintings. • The first 360-degree video screen, installed in the basketball arena of the Atlanta Hawks in America. 5 10 15 20 3 Turn over P61838A Source for use with Section B",
                "B": "Lehman’s: Who we are We sell simple, low-tech tools and equipment in a high-tech world. Most of the goods we sell are non-electrical such as wood-powered heaters and oil lamps. We are a family owned business and have operated since 1955. We began by making tools for our local community. We now send our products to over 85 countries. Our success has been built on product differentiation and we are known worldwide for our range of high quality, non-electrical goods. We make products including farm and garden tools, wooden toys for children, household equipment and outdoor furniture. We supply a wide range of tools that are no longer stocked elsewhere. Our mission is to provide a simpler life based on good values and traditions. We have skilled craftsmen who handmake tools for everyday tasks as well as design products and gifts to meet the needs of individual customers. Most of our products are made locally by skilled workers, many of whom have worked at Lehman’s for most of their lives. Many of our suppliers are based within 40 miles of our business in Ohio, America. Our products, such as furniture, oil lamps and tools have been featured in many well-known American Hollywood films, such as The Gangs of New York, Back to the Future and Pirates of the Caribbean. We are able to provide furniture and products for the film-sets that match the historical time periods of the films. Working at Lehman’s As well as a competitive salary, employee benefits include: • Breakfast with the owner; once a year, employees enjoy breakfast at a local restaurant with Lehman’s President • Purchase discount; all employees enjoy a generous price reduction for any products purchased from Lehman’s • Company events; employees are invited to attend various parties and events hosted by Lehman’s • Transportation; travel assistance is provided where required • Paid holiday on birthdays; full-time employees are given a paid day off on their birthday 5 10 15 20 25 30 4 P61838A Sources for use with Section C",
                "C": "Five-Star hotels Shangri-La Hotels, based in Hong Kong, is Asia’s leading luxury hotel group. It has the reputation of being one of the leading hotel groups in the world. Shangri-La Hotels owns over 100 hotels; they can be found in Asia, North America, the Middle East and Europe. New hotels are being built in Australia, Bahrain, Cambodia, Indonesia, Malaysia and Saudi Arabia. Shangri-La Hotels five-star luxury hotels can be recognised by the high standards found in its rooms, food and leisure facilities. The hotels have a reputation for providing a superior service to all guests and this separates them from their competition. The expectations of Shangri-La Hotels’ guests are met through the consistent quality of the service provided. Shangri-La Hotels employees Employees are referred to as family and they all have on-the-job training and guidance to maintain the superior service required of them. This means that all employees, old and new, can deliver the highest standard of service and comfort expected by guests. Shangri-La Hotels currently employs some of the most capable professionals in the industry. Many of its senior employees have been with the group for 20 years or more. This long service has seen those employees moving up the group’s hierarchy.",
                "D": "Training academy for Shangri-La Hotels employees and members of the public The Shangri-La Hotels academy is a training centre for hotel employees from the Shangri-La Hotels. The academy also accepts members of the public who pay a fee of $2,500 to undergo 12 weeks of classroom training. The students learn many aspects of hotel hospitality including hotel management, food and beverage service, laundry and housekeeping duties. “The academy is one of the most important and effective ways to train and prepare our future Shangri-La Hotels managers,” said Mr Angelini, senior manager of Shangri-La Hotels. “We believe the best way to ensure Shangri-La’s unique service is through intensive training. The academy helps to prepare hotel staff for the demanding job roles and creates opportunities for potential employees to join us.’’ Acknowledgements"
            }
        },
        {
            "idx": "668aa8783224d0b12a41af4f",
            "extracts": {
                "A": "The global chocolate market Chocolate is a multi-billion-dollar market and is expected to reach high levels of growth within the next few years. Rising incomes in many countries and the widespread availability of chocolate are leading to increased demand. However, uncertainty in the supply of cocoa, which is the main ingredient in chocolate, is likely to raise the cost of producing chocolate. This may be a major challenge for chocolate retailers. There are suggestions in the media that there are health benefits from consuming chocolate, particularly dark chocolate that contains a larger proportion of cocoa. Analysts believe that as well as increased demand for dark chocolate, other areas of growth will be: · festive chocolate · seasonal chocolate · organic chocolate · fair-trade chocolate The global chocolate market is segmented by type and sale frequency. Based on chocolate type, the market is classified as milk chocolate, dark chocolate, and white chocolate. The milk chocolate segment remains the largest selling chocolate. Based on sale frequency, the market is categorised as daily chocolate, premium chocolate and seasonal chocolate.",
                "B": "The top five global chocolate manufacturers (2018) Company Revenue 2018 ($USbn) Mars Wrigley Confectionery (USA) 18.00 Ferrero Group (Italy) 12.40 Mondelēz International (USA) 11.80 Meiji Co Ltd (Japan) 9.70 Hershey Co (USA) 7.80",
                "C": "Working at Ferrero The Ferrero Group, a family run business, started in 1946 and today is one of the largest chocolate companies in the world. Employees are referred to as ‘family’. All employees, from the day they start, are expected to involve themselves in all aspects of the business. Employees receive a competitive wage. Ferrero provides employees with extensive training programmes including on-the-job training and management support. Ferrero shows its employees respect, helps them grow in their careers, asks them for suggestions and welcomes their feedback.",
                "D": "In congested Istanbul, companies get goods to you fast There has been a rapid growth in the demand for shopping services in Istanbul, Turkey. These on-demand services are expanding because transportation can be slow. Businesses are making use of new technology, wages are rising and more people have access to smartphones. Shopping services such as Kapgel and Getir offer innovative delivery solutions to meet the needs of their customers. Both firms have different approaches, but aim to meet people’s immediate needs and develop customer loyalty by using technology to develop apps and deliver goods as quickly as possible. Kapgel has designed an app to allow customers to shop from a wide number of stores and supermarkets. The customer creates a basket of goods on the app and a delivery person shops for these items and delivers directly to the customer. Deliveries are made within one hour for a delivery fee of 5 Turkish Lira (US $0.85). Kapgel does not keep any stock and uses part-time and temporary delivery people, rather than employing workers on a permanent and full-time basis. Getir owns many warehouses around Istanbul to stock over 1,000 different products, including food items and small electrical goods. Customers select from the 1,000 items using an app on their smartphone. Getir employs over 350 people for this delivery business and have an average delivery time of 9 minutes and 6 seconds. Unlike Kapgel’s delivery fee, Getir adds a cost to each product. It has a minimum shopping total of 15 Turkish Lira (US $2.55) before it will deliver an order.",
                "E": "BiSU Water Delivery In Turkey, most tap water is not drinkable. Delivery services in the past were slow and not well organised. On-demand delivery services such as BiSU have changed the water delivery market in Turkey. Customers can now order water using an app on their smartphone. They can have it delivered quickly and at a time to suit them. BiSU has a large team of delivery drivers. The business was launched in 2015 and has expanded to many cities in Turkey, receiving over 100,000 orders a month from 38,000 users. Water prices depend on the brand requested and the region the water is delivered to.",
                "F": "The TOMS Story When he was a student, Blake Mycoskie visited many Argentinian villages. In some villages he found that children had no shoes. To help them Blake created his business, TOMS. It makes shoes and for every pair it sells to a customer a pair of shoes is given to a child. To date 80 million pairs of shoes have been given to children in 70 countries. TOMS is a responsible business with a focus on social, ethical and environmental issues. Its shoes are made from natural and sustainable materials and its shoe boxes have an 80% recycled content. The shoes are made in Argentina, China and Ethiopia. Once a year TOMS visits supplier factories to check they are following all appropriate legislation and support TOMS’ focus. Blake Mycoskie also started TOMS Eyewear. A similar principle is applied. To help people with sight problems a pair of spectacles is given to a person in need for every pair bought, or money is used to pay for eye operations. So far 600,000 people have directly benefited and the programme further supports community eye care programmes and creates jobs.",
                "G": "TOMS is struggling despite financial help Although TOMS has donated many pairs of shoes and helped many people with their eye-sight, it is not a charitable company and aims to make profits for its shareholders. TOMS had financial problems in 2014 and was given a $313m investment from a private company. The funding aimed to help TOMS grow faster and donate shoes more frequently. However, growth has been much slower than expected. Recently it has struggled to achieve high profit margins. In 2018, TOMS raised $91m in revenue, but less than $8m of it was profit. Analysts believe that the problems at TOMS are due to increased costs and the lack of development of its shoes. Since it was founded in 2006, the company has done little to expand beyond its original basic style of shoe. The portfolio of products is small and other companies have imitated the style of the non-lace shoe. Businesses like Skechers sell a similar style of shoe for half of the price of TOMS."
            }
        }
    ]
}

```


### Endpoint 9: `/task`

Returns all stored exam questions

#### Request

- **Method:** `GET`
- **URL:** `https://0.0.0.0:8000/task`
- **Query Parameters:**
  - `offset`: 0-based index of the page you need to get.
  - `length`: The number of documents that you want to get for this page.
  - `marks`: A list of marks wanted, e.g. 2,4,6 or [2,4,6] if you only want questions with 2, 4, and 6 points
  - `year`: A list of years wanted, e.g. 2019,2020 or [2019,2020]
  - `topic`: A 0-based index of the topic as it is stored in [topicEnum](#endpoint-8-utils-exam) array
#### Response

A list of questions.

Example response body for this URL(`http://0.0.0.0:8000/task?marks=2,3,4&year=2019&offset=1&length=6`):
```json

[
    {
        "_id": "668aa8733224d0b12a41af02",
        "content": "Calculate, to 2 decimal places, the percentage fall in the price of an Omega Seamaster watch.",
        "topic": null,
        "verified": null,
        "marks": 4,
        "year": 2019,
        "document_id": "668aa8733224d0b12a41af07",
        "page": 12
    },
    {
        "_id": "668aa8733224d0b12a41af03",
        "content": "Explain how Beaverbrooks could use the Boston matrix.",
        "topic": null,
        "verified": null,
        "marks": 4,
        "year": 2019,
        "document_id": "668aa8733224d0b12a41af07",
        "page": 13
    },
    {
        "_id": "668aa8743224d0b12a41af09",
        "content": "Using the data, calculate the income elasticity of demand (YED) for Primark in 2016. You are advised to show your working.",
        "topic": 2,
        "verified": null,
        "marks": 4,
        "year": 2019,
        "document_id": "668aa8743224d0b12a41af13",
        "page": 2
    },
    {
        "_id": "668aa8743224d0b12a41af0d",
        "content": "Define the term ‘entrepreneur’. (Extract C, line 2)",
        "topic": 0,
        "verified": null,
        "marks": 2,
        "year": 2019,
        "document_id": "668aa8743224d0b12a41af13",
        "page": 7
    },
    {
        "_id": "668aa8743224d0b12a41af0e",
        "content": "Construct a supply and demand diagram to show the impact on the market for smoothie drinks following damage to fruit crops caused by poor weather.",
        "topic": 2,
        "verified": null,
        "marks": 4,
        "year": 2019,
        "document_id": "668aa8743224d0b12a41af13",
        "page": 7
    },
    {
        "_id": "668aa8743224d0b12a41af14",
        "content": "Define the term ‘qualitative research’. (Extract A, line 7)",
        "topic": null,
        "verified": null,
        "marks": 2,
        "year": 2019,
        "document_id": "668aa8753224d0b12a41af1f",
        "page": 2
    }
]

```

### Endpoint 10: `/task/number`

Returns number of stored exam questions

#### Request

- **Method:** `GET`
- **URL:** `https://0.0.0.0:8000/task/number`
- **Query Parameters:**
  - `marks`: A list of marks wanted, e.g. 2,4,6 or [2,4,6] if you only want questions with 2, 4, and 6 points
  - `year`: A list of years wanted, e.g. 2019,2020 or [2019,2020]
  - `topic`: A 0-based index of the topic as it is stored in [topicEnum](#endpoint-8-utils-exam) array
#### Response

A number of questions corresponding to filters.

Example response body for the following URL(`http://0.0.0.0:8000/task/number?marks=2,3,4&year=2019`):
```json

15

```
### Endpoint 11: `/task`

Creates a question

#### Request

- **Method:** `POST`
- **URL:** `https://0.0.0.0:8000/task`
- **Request body (application\json):**
  - `content`: The text of the question
  - `topic`: The index of the topic
  - `verified`: Boolean (True if the topic is verified by a teacher)
  - `marks`: The number of points for the question
  - `year`: The year when the question was created
  - `document_id`: (Defaults to None) In case this question is taken from some document, here is the identification string (PydanticObjectID)
  - `page`: (Defaults to None) The number of page in the document, the question appeared on.

#### Response

The created question.

Example request body:
```json
{
    "content": "What is meant by social enterprise?",
    "topic": 2,
    "verified": false,
    "marks": 2,
    "year": 2019,
    "document_id": "668aa8733224d0b12a41af07",
    "page": 3
}
```

Example response body:
```json
{
    "_id": "668abf143224d0b12a41af52",
    "content": "What is meant by social enterprise?",
    "topic": 2,
    "verified": false,
    "marks": 2,
    "year": 2019,
    "document_id": "668aa8733224d0b12a41af07",
    "page": 3
}
```

### Endpoint 12: `/task/{task_id}`

Updates the question

#### Request

- **Method:** `PATCH`
- **URL:** `https://0.0.0.0:8000/task/{task_id}`
- **Request body (application\json):**
  - `_id`: PydanticObjectId of the question
  - `content`: The text of the question
  - `topic`: The index of the topic
  - `verified`: Boolean (True if the topic is verified by a teacher)
  - `marks`: The number of points for the question
  - `year`: The year when the question was created
  - `document_id`: (Defaults to None) In case this question is taken from some document, here is the identification string (PydanticObjectID)
  - `page`: (Defaults to None) The number of page in the document, the question appeared on.

#### Response

The updated question.

Example request body:
```json
{
    "_id": "668abf143224d0b12a41af52",
    "content": "What is meant by social enterprise?",
    "topic": 3,
    "verified": true,
    "marks": 4,
    "year": 2019,
    "document_id": "668aa8733224d0b12a41af07",
    "page": 3
}
```

Example response body:
```json
{
    "_id": "668abf143224d0b12a41af52",
    "content": "What is meant by social enterprise?",
    "topic": 3,
    "verified": true,
    "marks": 4,
    "year": 2019,
    "document_id": "668aa8733224d0b12a41af07",
    "page": 3
}

```

### Endpoint 13: `/task/{task_id}`

Gets the needed question

#### Request

- **Method:** `GET`
- **URL:** `https://0.0.0.0:8000/task/{task_id}`

#### Response

The requested question.

Example response body:
```json
{
    "_id": "668abf143224d0b12a41af52",
    "content": "What is meant by social enterprise?",
    "topic": 3,
    "verified": true,
    "marks": 4,
    "year": 2019,
    "document_id": "668aa8733224d0b12a41af07",
    "page": 3
}

```



### Endpoint 14: `/task/{task_id}`

Deletes the needed question

#### Request

- **Method:** `DELETE`
- **URL:** `https://0.0.0.0:8000/task/{task_id}`

#### Response

The deleted question.

Example response body:
```json
{
    "_id": "668abf143224d0b12a41af52",
    "content": "What is meant by social enterprise?",
    "topic": 3,
    "verified": true,
    "marks": 4,
    "year": 2019,
    "document_id": "668aa8733224d0b12a41af07",
    "page": 3
}

```


### Endpoint 15: `/task/{task_id}/predict`

Predicts the question's topic and updates it in the database

#### Request

- **Method:** `POST`
- **URL:** `https://0.0.0.0:8000/task/{task_id}/predict`

#### Response

The requested question.

Example response body:
```json
{
    "_id": "668abf143224d0b12a41af52",
    "content": "What is meant by social enterprise?",
    "topic": 2,
    "verified": false
    "marks": 4,
    "year": 2019,
    "document_id": "668aa8733224d0b12a41af07",
    "page": 3
}

```

