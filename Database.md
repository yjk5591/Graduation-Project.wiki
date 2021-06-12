### **Database**
-------------

Database implementation by Excel file

<br/><br/>

**Academic Schedule**

* In dates

* Yearly

* From 2017

* Excel DB Format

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

* Every subjects

* Usually formed by individual phone number

* Sorted by name

* Only professors with number offered in university homepage will be provided

* Excel DB Format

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

* Sorted by year from 2015

* Categorized with each departments

* Page number for academic handbook in university handbook of searched department will be provided

<br/>

**FAQ**

* Keywords are existed

* Show around 10 lists by entering keywords

* List created by crawling

<br/>