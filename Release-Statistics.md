Head over to: https://console.cloud.google.com/bigquery

```SQL
#standardSQL 

SELECT file.version, COUNT(*) AS num_downloads FROM `bigquery-public-data.pypi.file_downloads` 
WHERE 
  file.project = 'pyterrier' 
  AND starts_with(file.version, '1')
  AND DATE(timestamp) BETWEEN DATE_SUB(CURRENT_DATE(), INTERVAL 90 DAY) AND CURRENT_DATE() 
  GROUP BY file.version
  ORDER BY file.version

```

NB: update package to be 'pyterrier'

Use the following SQL:
```SQL

#standardSQL
SELECT DATE(timestamp) d, COUNT(*) AS num_downloads
FROM `bigquery-public-data.pypi.file_downloads`
WHERE file.project = 'python-terrier'
  -- Only query the last 30 days of history
  AND DATE(timestamp)
    BETWEEN DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY)
    AND CURRENT_DATE()
  GROUP BY  d
  ORDER BY d
```

count by version and by date
```SQL
SELECT DATE(timestamp) d, file.version v, COUNT(*) AS num_downloads
FROM `bigquery-public-data.pypi.file_downloads`
WHERE file.project = 'python-terrier'
  -- Only query the last 30 days of history
  AND DATE(timestamp)
    BETWEEN DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY)
    AND CURRENT_DATE()
  GROUP BY d, v
  ORDER BY d DESC, v
```

count by OS:
```SQL

SELECT details.system.name v, COUNT(*) AS num_downloads
FROM `bigquery-public-data.pypi.file_downloads`
WHERE file.project = 'python-terrier'
  -- Only query the last 30 days of history
  AND DATE(timestamp)
    BETWEEN DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY)
    AND CURRENT_DATE()
  GROUP BY v
  ORDER BY v

```

count Python version in last 30 days:
```SQL

SELECT REGEXP_EXTRACT(details.python, r'\d.\d.') v, COUNT(*) AS num_downloads
FROM `bigquery-public-data.pypi.file_downloads`
WHERE file.project = 'python-terrier'
  -- Only query the last 30 days of history
  AND DATE(timestamp)
    BETWEEN DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY)
    AND CURRENT_DATE()
  GROUP BY v
  ORDER BY v
```

countries
```SQL 


SELECT country_code v, COUNT(*) AS num_downloads
FROM `bigquery-public-data.pypi.file_downloads`
WHERE file.project = 'python-terrier'
  -- Only query the last 30 days of history
  AND DATE(timestamp)
    BETWEEN DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY)
    AND CURRENT_DATE()
  GROUP BY  v
  ORDER BY  num_downloads DESC
  
```