# APP, 날짜별, 응답시간의 합(elapsed_sum) 순으로 정렬
```sql
select b.name, a.* from S_APPL a, APPLS b
where a.APPL_HASH = b.hash
and a.agent_id = 'M1A'
order by a.log_dt desc, a.elapsed_sum desc
```

# SQL, 날짜별, 응답시간의 합 순으로 정렬
```sql
select b.name, a.* from s_sqls a, sqls b
where a.sql_hash = b.hash and a.agent_id = 'M1A'
order by a.log_dt desc, a.elapsed_sum desc
```

# 시간대별 동시사용자수
```sql
select * from s_perf_x
where agent_id = 'M1A'
order by log_dt desc, log_hh desc
```
# 10분당 어플리케이션 수행 프로파일링
```sql
select b.name, a.* from APPL_10M_03 a, APPLS b
where a.appl_hash = b.hash and 
agent_id = 'M1A'
order by a.log_dt desc,a.log_hh desc, a.log_mm desc, a.elapsed_sum desc
```

# 10 분당 어플리케이션당 SQL 수행
```sql
select c.name, (a.elapsed_sum / a.cnt) as average,  a.* from APPL_SQLTX_11 a, appls b, sqls c
where a.appl_hash = b.hash
and a.sqltx_hash = c.hash
and a.log_dt = '20150811'
and a.log_hh = '15'
and a.log_mm = '00'
and a.agent_id = 'M1A'
and b.name = 'URL'
order by a.elapsed_sum desc
```

# 프로토콜 캐시 히트율 구하기
```sql
select c.name, (a.elapsed_sum / a.cnt) as average, (1 - (cast(a.cnt as float) / d.cnt)) as hit, a.cnt,  a.* from APPL_SQLTX_11 a, appls b, sqls c, APPL_10M_11 d
where a.appl_hash = b.hash
and a.sqltx_hash = c.hash
and a.log_dt = '20150811'
and a.log_hh = '15'
and a.log_mm = '00'
and a.agent_id = 'M1C'
and b.name like '%QUERY%'
and a.appl_hash = d.appl_hash
and a.log_dt = d.log_dt
and a.log_hh = d.log_hh
and a.log_mm = d.log_mm
and a.agent_id = d.agent_id
order by a.elapsed_sum desc
```

# 병목구간(프로토콜) 확인
```sql
select b.name, (a.elapsed_sum / a.cnt) as average, a.* from S_APPL a, APPLS b
where a.APPL_HASH = b.hash
and a.LOG_DT = '20150810'
and (a.elapsed_sum / a.cnt) > 100
order by a.cnt desc
```

# 병목구간(SQL) 확인
```sql
select (a.elapsed_sum / a.cnt) as average, a.*, b.name from s_sqls a, sqls b
where a.sql_hash = b.hash
and a.LOG_DT = '20150810'
and (a.elapsed_sum / a.cnt) > 50
order by a.cnt desc
```

# Derby 접속방법
```java
@Bean
public DataSource dataSourceDerby() {
	BasicDataSource dataSource = new BasicDataSource();
	dataSource.setDriverClassName("org.apache.derby.jdbc.ClientDriver");
	dataSource.setUrl("jdbc:derby://IP/jennifer"); // 기본설정은 jeniffer
	dataSource.setUsername("id");
	dataSource.setPassword("pw");
	return dataSource;
}
```