
### **Title**
-------------

GT(Gachon Tars)

* Origin: It comes from the movie "Interstellar", we wish this program can be your best secretary to help your school life.

<br/>

![image](https://user-images.githubusercontent.com/64190196/121782238-87b91300-cbe3-11eb-8557-2b33ae5ed3bf.png)

### **Purpose**
-------------

![image](https://user-images.githubusercontent.com/64190196/121786550-62380380-cbfb-11eb-8c58-44d9c106045c.png)

- To reduce difficulties to searching required information for school life

- Too much sequences to access data we need

- Using dialog interface to access data more easier

- Think that it will be better to get required info by interactive interface

- FAQ chat program + simple entertainment

- FAQ system for several info including phone number, schedule, graduation requirements, and etc.

### **Installation Environment**
-------------

- Kakaotalk API Openbuilder

- Python 3.9

- MySQL

- Microsoft Excel

![image](https://user-images.githubusercontent.com/64190196/121782937-10857e00-cbe7-11eb-81f3-d2f91103b015.png)

### **To Access**
-------------

**Adding GT**

<br/>

**1. Search GT in Openchat screen**

![image](https://user-images.githubusercontent.com/64190196/121787036-bf818400-cbfe-11eb-9a51-96aa06403457.png)

                                                       [Search GT]

**2. Add GT plus channel**

![image](https://user-images.githubusercontent.com/64190196/121787048-d1fbbd80-cbfe-11eb-8f77-5fe648b68fd7.png)
![image](https://user-images.githubusercontent.com/64190196/121787044-ca3c1900-cbfe-11eb-9424-590e4b985bb1.png)

                                                         [Add GT]

<br/>

### **Function Introduction**
-------------

**3. Using GT**

![image](https://user-images.githubusercontent.com/64190196/121787064-f6f03080-cbfe-11eb-8c51-8606a4bd5862.png)
![image](https://user-images.githubusercontent.com/64190196/121787067-fa83b780-cbfe-11eb-831c-693b89751e59.png)

                                                [Contact List & Location]

![image](https://user-images.githubusercontent.com/64190196/121787105-2f900a00-cbff-11eb-9716-48d23af7a020.png)

                                                       [Schedule]

![image](https://user-images.githubusercontent.com/64190196/121787116-47678e00-cbff-11eb-80f5-d1698f24541a.png)

                                                [Graduation Requirements]

![image](https://user-images.githubusercontent.com/64190196/121787132-6108d580-cbff-11eb-868f-196e35595888.png)

                                                         [FAQ]

<br/>

### **Key Features**
-------------

**Key Features of GT**

![image](https://user-images.githubusercontent.com/64190196/121787232-e1c7d180-cbff-11eb-9cf1-47d7b62b10e5.png)
![image](https://user-images.githubusercontent.com/64190196/121787255-03c15400-cc00-11eb-9ab5-4d3df26ccf43.png)
![image](https://user-images.githubusercontent.com/64190196/121787293-3ff4b480-cc00-11eb-98fb-706693d9d0cc.png)

                                                    [Recommendation]

![image](https://user-images.githubusercontent.com/64190196/121787297-48e58600-cc00-11eb-8da2-85abaf008edf.png)
![image](https://user-images.githubusercontent.com/64190196/121787323-6581be00-cc00-11eb-8fc2-0553ee9a3018.png)

                                                  [Self Re-think System]

<br/>

### **Kakaotalk Openbuilder**
-------------

* Opened a HTTP API server to handle cases of the same pattern of questions but with different cases more efficiently.

* HTTP server and kakaotalk openbuilder server give and take the http post request and response.

<br/>

**Implementation**

1. Get Input Question

2. Classify Question

3. Analyze Question

4. Access Server & DB

5. Return Output

<br/>

![image](https://user-images.githubusercontent.com/64190196/121785450-cc997580-cbf4-11eb-9fbf-a73b74db934c.png)

                                                     [Overall Process]

<br/>

**1. Get Input Question**

![image](https://user-images.githubusercontent.com/64190196/121785508-15512e80-cbf5-11eb-9226-699514f79405.png)

                                                [Machine Learning Training]

**2. Classify Question**

![image](https://user-images.githubusercontent.com/64190196/121785517-24d07780-cbf5-11eb-86df-d03a30856721.png)

                                                    [Classify Question]

**3. Analyze Question**

![image](https://user-images.githubusercontent.com/64190196/121785544-56494300-cbf5-11eb-9d4b-d596322bf691.png)

                                                     [Analyze Question]

**4. Access Server & DB**

![image](https://user-images.githubusercontent.com/64190196/121785554-6bbe6d00-cbf5-11eb-8f0b-e072df461e82.png)
![image](https://user-images.githubusercontent.com/64190196/121785571-8264c400-cbf5-11eb-97eb-965a41710717.png)

                                                    [Access Server & DB]

**5. Return Output**

![image](https://user-images.githubusercontent.com/64190196/121785583-94defd80-cbf5-11eb-87d7-6f6f590db23f.png)

                                                       [Return Output]

<br/>

### **Database**
-------------

Database implementation by Excel file

<br/><br/>

**Academic Schedule**

* In dates

* Yearly

* From 2017

* Excel DB Format
* [Schedule DB]

![image](https://user-images.githubusercontent.com/64190196/121788522-daf18c80-cc08-11eb-9da5-f8f29f7939fe.png)
![image](https://user-images.githubusercontent.com/64190196/121788526-df1daa00-cc08-11eb-8fc9-ea447165e422.png)

<br/>

**Contact List**

* Every subjects

* Usually formed by individual phone number

* Sorted by name

* Only professors with number offered in university homepage will be provided

* Excel DB Format

* [Contact DB]
![image](https://user-images.githubusercontent.com/64190196/121788517-d2995180-cc08-11eb-97b2-6e4ca7b275ae.png)
![image](https://user-images.githubusercontent.com/64190196/121788520-d62cd880-cc08-11eb-9f7b-eb5728166301.png)

<br/>

**Graduation Requirements**

* Sorted by year from 2015

* Categorized with each departments

* Page number for academic handbook in university handbook of searched department will be provided

* [Graduation Requirements DB]

<br/>

![image](https://user-images.githubusercontent.com/64190196/121788529-e2b13100-cc08-11eb-93ed-caeb2c955c06.png)
![image](https://user-images.githubusercontent.com/64190196/121788533-e5138b00-cc08-11eb-8f32-06db85d16231.png)



<br/>


**Recommendation**

* [Cafe DB]

![image](https://user-images.githubusercontent.com/64190196/121788536-e9d83f00-cc08-11eb-9b66-2933dba17113.png)
![image](https://user-images.githubusercontent.com/64190196/121788541-efce2000-cc08-11eb-836b-a9c943851e7e.png)

<br/>

### **Codes**
-------------

**Academic Schedule**

* [Database Integration _ Academic Schedule]
```
def search_schedule(sem, name):
    conn = pymysql.connect(host='localhost', user='root', password='1234', db='gcf', charset='utf8')
    try:
        with conn.cursor() as curs:
            start = None
            end = None
            sem = sem[0:1]
            sql1 = "SELECT START FROM SCHEDULE WHERE NAME=\""+name + "\" AND SEMESTER=\"" + sem + "\" "
            curs.execute(sql1)
            rs = curs.fetchall()

            for row in rs:
                for data in row:
                    print(data, end=" ")
                    start = data
                print()

            sql2 = "SELECT END FROM SCHEDULE WHERE NAME=\"" + name + "\" AND SEMESTER=\"" + sem + "\" "
            curs.execute(sql2)
            rs = curs.fetchall()

            for row in rs:
                for data in row:
                    print(data, end=" ")
                    end = data
                print()

            return start, end
    finally:
        conn.close()
```

* [API RES/REQ _ Academic Schedule]
```
@app.route('/schedule', methods=['POST'])
def schedule():
    req = request.get_json()

    semester = req["action"]["detailParams"]["학기"]["value"]
    schedule_name = req["action"]["detailParams"]["학사일정"]["value"]
    year = req["action"]["detailParams"]["년도"]["value"]

    print("받은 파라미터: ", semester, schedule_name, year)

    start, end = search_schedule(semester, schedule_name)
    if start == None:
        text = "해당 정보가 존재하지 않습니다."
    elif start != None and end != None:
        text = year + "년 " + semester + " " + schedule_name + " 일정은 " + str(start)[0:10] + "부터 " + str(end)[0:10] + " 까지입니다"
    elif start != None and end == None:
        text = year + "년 " + semester + " " + schedule_name + " 일정은 " + str(start)[0:10] + " 입니다"

    res = {
        "version": "2.0",
        "template": {
            "outputs": [
                {
                    "simpleText": {
                        "text": text
                    }
                }
            ]
        }
    }

    return jsonify(res)
```

<br/>


**Contact List**

* [Database Integration _ Contact List]

```
def search_contact(name, way):
    conn = pymysql.connect(host='localhost', user='root', password='1234', db='gcf', charset='utf8')
    try:
        with conn.cursor() as curs:
            sql = "SELECT " + way + " FROM CONTACT WHERE NAME=\""+name + "\""
            curs.execute(sql)
            rs = curs.fetchall()

            for row in rs:
                for data in row:
                    print(data, end=" ")
                    value = data
                print()

            return value
    finally:
        conn.close()

```
* [API RES/REQ _ Contact List]
```

@app.route('/contact', methods=['POST'])
def contact():

    req = request.get_json()
    contactWay = req["action"]["detailParams"]["ContactWay"]["value"]
    who = req["action"]["detailParams"]["Professor"]["value"]

    print("contactWay: "+contactWay+ "   Who: "+who)

    if contactWay == "연락처":
        way = "NUMBER"
        #number = read_excel(who, 3)
        number = search_contact(who, way)
        if number == None:
            text = "연락처가 등록되어있지 않습니다. 죄송합니다."
        else:
            text = who + " 교수님의 사무실 번호는 " + str(number) + " 입니다."
    elif contactWay == "위치":
        #loc = read_excel(who, 4)
        way = "LOC"
        loc = search_contact(who, way)
        if loc == None:
            text = "위치가 등록되어있지 않습니다. 죄송합니다."
        else:
            text = who + " 교수님의 사무실 위치는 " + str(loc) + " 입니다."

        loc, lecture = search_lecture(who)
        if lecture != None and loc != None:
            text = text + " 현재 " + loc + "에서 " + lecture + " 강의 중이십니다."



    elif contactWay == "이메일":
        text = "이메일 기능은 준비 중입니다."
    res = {
        "version": "2.0",
        "template": {
            "outputs": [
                {
                    "simpleText": {
                        "text": text
                    }
                }
            ]
        }
    }

    return jsonify(res)

```
<br/>


**Graduation Requirements**

* [Database Integration _ Graduation Requirements]
```
def search_grad(major, stdnum):
    conn = pymysql.connect(host='localhost', user='root', password='1234', db='gcf', charset='utf8')
    try:
        with conn.cursor() as curs:
            first = None
            second = None
            stdnum = stdnum[0:2]
            sql1 = "SELECT FIRST FROM GRAD WHERE NAME=\""+major + "\" AND STDNUM=\"" + stdnum + "\" "
            curs.execute(sql1)
            rs = curs.fetchall()

            for row in rs:
                for data in row:
                    print(data, end=" ")
                    first = data
                print()

            sql2 = "SELECT SECOND FROM GRAD WHERE NAME=\""+major + "\" AND STDNUM=\"" + stdnum + "\" "
            curs.execute(sql2)
            rs = curs.fetchall()

            for row in rs:
                for data in row:
                    print(data, end=" ")
                    second = data
                print()

            return first, second
    finally:
        conn.close()
```

* [API RES/REQ _ Graduation Requirements]
```
@app.route('/gr', methods=['POST'])
def gradient():
    req = request.get_json()
    std_num = req["action"]["detailParams"]["학번"]["value"]
    major = req["action"]["detailParams"]["Major"]["value"]

    url = grad_url(std_num)
    first, second = search_grad(major, std_num)
    if first == None:
        text = "해당 정보가 존재하지 않습니다."
    elif first != None and second != None:
        text = major + " " + std_num + "학번의 졸업요건은 " + url + " 해당 링크의 " + first + ", " + second + " 페이지에 기재되어있습니다."
    elif first != None and second == None:
        text = major + " " + std_num + "학번의 졸업요건은 " + url + " 해당 링크의 " + first + " 페이지에 기재되어있습니다."
    res = {
        "version": "2.0",
        "template": {
            "outputs": [
                {
                    "simpleText": {
                        "text": text
                    }
                }
            ]
        }
    }

    return jsonify(res)
```

<br/>

**FAQ**

* [Web Crawling _ FAQ]
```
def search_FAQ(keyword):
    url = f"https://www.gachon.ac.kr/affairs/info/04.jsp?pageNum=0&pageSize=10&delYn=N&approve=&answer=&secret=&boardType_seq=341&searchopt=title&searchword={keyword}&x=0&y=0"

    page = requests.get(url)
    soup = BeautifulSoup(page.content, "html.parser")

    total = soup.find(attrs={'class': 'total'}).text.split()[1]

    title_list = []
    content_list = []

    if (total == 0):
        print("There's no result from keyword : " + keyword)
    else:
        print("Total number of answers are : " + total)
        titles = soup.find(attrs={'class': "faq_list"}).find_all('a')
        a = 0
        for title in titles:
            asd = title.text.strip()
            title_list.append(asd)

    if (total == 0):
        print("There's no result from keyword : " + keyword)
    else:
        print("Total number of answers are : " + total)
        titles2 = soup.find(attrs={'class': "faq_list"}).find_all('dd')
        a = 0
        for title2 in titles2:
            asd = title2.text.strip()
            content_list.append(asd)

    return title_list, content_list
```
* [API RES/REQ _ FAQ]
```
@app.route('/faq', methods=['POST'])
def faq():
    req = request.get_json()
    keyword = req["action"]["detailParams"]["Keyword"]["value"]

    title, content = search_FAQ(keyword)

    text = [keyword + "관련 FAQ입니다.\n"]

    for i in range(len(title)):
        t = "Q. " + title[i] + "\n" + "A. " + content[i] + "\n\n"
        text.append(t)

    text = "".join(text)
    print(text)

    res = {
        "version": "2.0",
        "template": {
            "outputs": [
                {
                    "simpleText": {
                        "text": text
                    }
                }
            ]
        }
    }

    return jsonify(res)
```

<br/>


**Check Ongoing Lectures**

* [Database Integration _ Check Ongoing Lectures]
```
def search_contact(name, way):
    conn = pymysql.connect(host='localhost', user='root', password='1234', db='gcf', charset='utf8')
    try:
        with conn.cursor() as curs:
            sql = "SELECT " + way + " FROM CONTACT WHERE NAME=\""+name + "\""
            curs.execute(sql)
            rs = curs.fetchall()

            for row in rs:
                for data in row:
                    print(data, end=" ")
                    value = data
                print()

            return value
    finally:
        conn.close()
```

<br/>


**Recommendation**

* [Database Integration _ Recommendation]
```
def search_study():
    conn = pymysql.connect(host='localhost', user='root', password='1234', db='gcf', charset='utf8')
    weekday, time, minute = get_time()
    now_time = time*100 + minute

    loc = None
    lecture = None

    cafe_list = []
    cafe = None

    if weekday == "토" or weekday == "일":
        weekday = "주말"
    else:
        weekday = "평일"

    try:
        with conn.cursor() as curs:
            sql = "SELECT NAME, START, END, DISTANCE FROM CAFE WHERE DAY=\""+ weekday + "\""
            curs.execute(sql)
            rs = curs.fetchall()

            for row in rs:
                if int(row[1]) < now_time and int(row[2]) > now_time:
                    cafe_list.append([row[0], int(row[3])])

            if len(cafe_list) > 1:
                cafe_list.sort(key=lambda x: x[1])
                cafe = cafe_list[0][0]

            return cafe

    finally:
        conn.close()
```
* [API RES/REQ _ Recommendation]
```
@app.route('/study', methods=['POST'])
def study():

    weekday, time, minute = get_time()

    if weekday != "토" and weekday != "일" and time >= 9 and time <= 17:
        text = "중앙도서관이 현재 운영 중입니다. 도서관에서 공부는 어떠신가요?"
    else:
        cafe_name = search_study()
        if cafe_name != None:
            text = "현재 운영 중인 가장 가까운 카페 " + cafe_name + "에 방문하시는 건 어떠신가요?"
        else:
            text = "너무 한적한 시간이네요. 가벼운 산책은 어떠신가요?"

    res = {
        "version": "2.0",
        "template": {
            "outputs": [
                {
                    "simpleText": {
                        "text": text
                    }
                }
            ]
        }
    }

    return jsonify(res)
```

<br/>

### **Member Information**
-------------
**Park Gisung**

* Student ID number: 201533642

* Department: Software

* Email address: 96sean@naver.com

**Yeo Junku**

* Student ID Number: 201635824

* Department: Software

* Email address: yjk5591@naver.com

**Lee Sora**

* Student ID Number: 201835489

* Department: Software

* Email address: ehrqor39@naver.com

<br/>

### **PPT**
--------
[졸업작품3_Final.pptx](https://github.com/yjk5591/Graduation-Project/files/6643012/3_Final.pptx)

<br/>
