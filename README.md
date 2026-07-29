[lok sabha sales.sql](https://github.com/user-attachments/files/30505761/lok.sabha.sales.sql)
use project;
create database indiaelection;
use indiaelection;
SELECT 
    COUNT(DISTINCT `Constituency ID`) AS Total_No_Seat
FROM
    constituencywise_results;
select State,count( distinct `Const. No.`) as `No of Seats`
from statewise_results
group by State
order by `No of Seats` desc;

SELECT 
    s.State, COUNT(distinct cr.`Constituency ID`) AS total_no_of_seats
FROM
    constituencywise_results cr
        JOIN
    statewise_results sr ON cr.`Parliament Constituency` = sr.`Parliament Constituency`
    join 	states s on s.`State ID`=sr.`State ID`
group by s.State
order by  s.State desc
;



SELECT 
    s.State AS State_Name,
    COUNT(DISTINCT swr.`Parliament Constituency`) AS No_of_Parliament_Constituencies
FROM 
    statewise_results swr
JOIN 
    states s
ON 
    swr.`State ID` = s.`State ID`
GROUP BY 
    s.State
ORDER BY 
    State_Name ;
SELECT 
    SUM(CASE 
            WHEN Party IN (
                'Bharatiya Janata Party - BJP', 
                'Telugu Desam - TDP', 
                'Janata Dal  (United) - JD(U)',
                'Shiv Sena - SHS', 
                'AJSU Party - AJSUP', 
                'Apna Dal (Soneylal) - ADAL', 
                'Asom Gana Parishad - AGP',
                'Hindustani Awam Morcha (Secular) - HAMS', 
                'Janasena Party - JnP', 
                'Janata Dal  (Secular) - JD(S)',
                'Lok Janshakti Party(Ram Vilas) - LJPRV', 
                'Nationalist Congress Party - NCP',
                'Rashtriya Lok Dal - RLD', 
                'Sikkim Krantikari Morcha - SKM'
            ) THEN Won
            ELSE 0 
        END) AS NDA_Total_Seats_Won
FROM 
    partywise_results;

-- Seats Won by NDA Allianz Parties
select party,sum(won) as no_of_seats_won 
from partywise_results
where party IN (
                'Bharatiya Janata Party - BJP', 
                'Telugu Desam - TDP', 
                'Janata Dal  (United) - JD(U)',
                'Shiv Sena - SHS', 
                'AJSU Party - AJSUP', 
                'Apna Dal (Soneylal) - ADAL', 
                'Asom Gana Parishad - AGP',
                'Hindustani Awam Morcha (Secular) - HAMS', 
                'Janasena Party - JnP', 
                'Janata Dal  (Secular) - JD(S)',
                'Lok Janshakti Party(Ram Vilas) - LJPRV', 
                'Nationalist Congress Party - NCP',
                'Rashtriya Lok Dal - RLD', 
                'Sikkim Krantikari Morcha - SKM'
            ) 
group by party
order by no_of_seats_won desc;

alter table partywise_results
add column party_alliance varchar(10);
-- I.N.D.I.A Allianz
UPDATE partywise_results
SET party_alliance = 'I.N.D.I.A'
WHERE party IN (
    'Indian National Congress - INC',
    'Aam Aadmi Party - AAAP',
    'All India Trinamool Congress - AITC',
    'Bharat Adivasi Party - BHRTADVSIP',
    'Communist Party of India  (Marxist) - CPI(M)',
    'Communist Party of India  (Marxist-Leninist)  (Liberation) - CPI(ML)(L)',
    'Communist Party of India - CPI',
    'Dravida Munnetra Kazhagam - DMK',	
    'Indian Union Muslim League - IUML',
    'Jammu & Kashmir National Conference - JKN',
    'Jharkhand Mukti Morcha - JMM',
    'Kerala Congress - KEC',
    'Marumalarchi Dravida Munnetra Kazhagam - MDMK',
    'Nationalist Congress Party Sharadchandra Pawar - NCPSP',
    'Rashtriya Janata Dal - RJD',
    'Rashtriya Loktantrik Party - RLTP',
    'Revolutionary Socialist Party - RSP',
    'Samajwadi Party - SP',
    'Shiv Sena (Uddhav Balasaheb Thackrey) - SHSUBT',
    'Viduthalai Chiruthaigal Katchi - VCK'
);
set sql_safe_updates=0;
UPDATE partywise_results
SET party_alliance = 'NDA'
WHERE party IN (
    'Bharatiya Janata Party - BJP',
    'Telugu Desam - TDP',
    'Janata Dal  (United) - JD(U)',
    'Shiv Sena - SHS',
    'AJSU Party - AJSUP',
    'Apna Dal (Soneylal) - ADAL',
    'Asom Gana Parishad - AGP',
    'Hindustani Awam Morcha (Secular) - HAMS',
    'Janasena Party - JnP',
    'Janata Dal  (Secular) - JD(S)',
    'Lok Janshakti Party(Ram Vilas) - LJPRV',
    'Nationalist Congress Party - NCP',
    'Rashtriya Lok Dal - RLD',
    'Sikkim Krantikari Morcha - SKM'
);
UPDATE partywise_results
SET party_alliance = 'OTHER'
WHERE party_alliance IS NULL;
-- Which party alliance (NDA, I.N.D.I.A, or OTHER) won the most seats across all states?
select * from partywise_results;

select party_alliance,sum(won) as seat_won
 from partywise_results
 group by  party_alliance
 order by seat_won desc;
 -- Which party alliance (NDA, I.N.D.I.A, or OTHER) won the most seats across all states?
SELECT 
    partywise_results.party_alliance AS allience,
    COUNT(`Constituency ID`) `seats won`
FROM
    constituencywise_results
        CROSS JOIN
    partywise_results
WHERE
    constituencywise_results.`Party ID` = partywise_results.`Party ID`
GROUP BY allience
;
-- Winning candidate's name, their party name, total votes, and the margin of victory for a specific state and constituency?

-- constituencywise_results , partywise_results ,states
SELECT 
    constituencywise_results.`Winning Candidate` AS `name of candidate`,
    partywise_results.Party,
    constituencywise_results.`Total Votes`,
    constituencywise_results.Margin,
    statewise_results.State,
    constituencywise_results.`Constituency Name`
FROM
    constituencywise_results
        JOIN
    partywise_results ON constituencywise_results.`Party ID` = partywise_results.`Party ID`
        JOIN
    statewise_results ON statewise_results.`Parliament Constituency` = constituencywise_results.`Parliament Constituency`;
-- What is the distribution of EVM votes versus postal votes for candidates in a  constituency?

SELECT 
    constituencywise_results.`Constituency Name`,
    constituencywise_details.Party,
    constituencywise_details.`EVM Votes`,
    constituencywise_details.`Postal Votes`
FROM
    constituencywise_details
        JOIN
    constituencywise_results ON constituencywise_results.`Constituency ID` = constituencywise_details.`Constituency ID`;


-- Which parties won the most seats in a particular  State, and how many seats did each party win?
SELECT 
    cd.Party,
    sr.State,
    COUNT(*) AS Seats_Won
FROM 
    constituencywise_results cr
JOIN 
    constituencywise_details cd 
        ON cd.`Constituency ID` = cr.`Constituency ID`
       AND cd.Candidate = cr.`Winning Candidate`
JOIN 
    statewise_results sr 
        ON sr.`Parliament Constituency` = cr.`Parliament Constituency`
GROUP BY 
    sr.State, cd.Party
ORDER BY 
    sr.State, Seats_Won DESC;


-- Which parties won the most seats in  State, and how many seats did each party win?

SELECT 
    partywise_results.Party,
    states.State,
    COUNT(*) AS `no of seats won`
FROM
    constituencywise_results
        JOIN
    partywise_results ON constituencywise_results.`Party ID` = partywise_results.`Party ID`
        JOIN
statewise_results sr ON TRIM(LOWER(sr.`Parliament Constituency`)) = TRIM(LOWER(constituencywise_results.`Parliament Constituency`))
        JOIN
    states ON states.`State ID` = sr.`State ID`
GROUP BY partywise_results.Party , states.State
order by states.State,`no of seats won` desc;
	
    

-- Which parties won the most seats in s State, and how many seats did each party win?

with cte as(

SELECT 
    partywise_results.Party,
    states.State,
    COUNT(*) AS `no of seats won`
FROM
    constituencywise_results
        JOIN
    partywise_results ON constituencywise_results.`Party ID` = partywise_results.`Party ID`
        JOIN
statewise_results sr ON TRIM(LOWER(sr.`Parliament Constituency`)) = TRIM(LOWER(constituencywise_results.`Parliament Constituency`))
        JOIN
    states ON states.`State ID` = sr.`State ID`
GROUP BY partywise_results.Party , states.State
order by states.State,`no of seats won` desc)
select party,state,`no of seats won`
from (select *,dense_rank() over(partition by state order by `no of seats won` desc) as rn
from cte)
t
where rn=1
order by state;
	

-- What is the total number of seats won by each party alliance (NDA, I.N.D.I.A, and OTHER)
--  in each state for the India Elections 2024
SELECT 
    pr.party_alliance, s.State, COUNT(*) AS no_of_seats
FROM
    constituencywise_results cwr
        JOIN
    partywise_results pr ON cwr.`Party ID` = pr.`Party ID`
        JOIN
    statewise_results sr ON sr.`Parliament Constituency` = cwr.`Parliament Constituency`
        JOIN
    states s ON s.`State ID` = sr.`State ID`
GROUP BY pr.party_alliance , s.State
ORDER BY pr.party_alliance DESC;
SELECT 
    s.state,
    SUM(CASE
        WHEN pr.party_alliance = 'I.N.D.I.A' THEN 1
        ELSE 0
    END) AS 'Indi  seats',
    SUM(CASE
        WHEN pr.party_alliance = 'OTHER' THEN 1
        ELSE 0
    END) AS 'others  seats',
    SUM(CASE
        WHEN pr.party_alliance = 'NDA' THEN 1
        ELSE 0
    END) AS 'NDA  seats'
FROM
    constituencywise_results cwr
        JOIN
    statewise_results swr ON cwr.`Parliament Constituency` = swr.`Parliament Constituency`
        JOIN
    partywise_results pr ON pr.`Party ID` = cwr.`Party ID`
        JOIN
    states s ON s.`State ID` = swr.`State ID`
GROUP BY s.state
ORDER BY s.state;




 -- Which candidate received the highest number of EVM votes in each constituency (Top 10)?
select * from ( SELECT 
    cwd.Candidate,cr.`Parliament Constituency` ,cwd.`EVM Votes`,
    rank() over(partition by cr.`Parliament Constituency` order by cwd.`EVM Votes` desc) as rn
FROM
    constituencywise_details cwd
        JOIN
    constituencywise_results cr ON cwd.`Constituency ID` = cr.`Constituency ID`) t
where rn=1
limit 10
;
-- Which candidate won and which candidate was the runner-up in each constituency of State for the 2024 elections?
with cte as(select 
	cwd.Candidate,cwd.`EVM Votes`+cwd.`Postal Votes`as total_votes ,
    rank() over(partition by cr.`Parliament Constituency`order by  cwd.`EVM Votes`+cwd.`Postal Votes`) as rn,cr.`Constituency Name`
    
    from constituencywise_details cwd join constituencywise_results cr 
    on cwd.`Constituency ID`=cr.`Constituency ID`
  )
  select candidate,`Constituency Name`,
		case 
			when rn=1 then "winner"
			when rn=2 then "runner"
		end as result
        from cte
        
;




















WITH ranked_candidates AS (
    SELECT 
        s.State,
        cr.`Parliament Constituency`,
        cd.Candidate,
        cd.`EVM Votes` + cd.`Postal Votes` AS total_votes,
        ROW_NUMBER() OVER (
            PARTITION BY s.State, cr.`Parliament Constituency`
            ORDER BY cd.`EVM Votes` + cd.`Postal Votes` DESC
        ) AS rn
    FROM constituencywise_details cd
    JOIN constituencywise_results cr 
        ON cd.`Constituency ID` = cr.`Constituency ID`
    JOIN statewise_results sr 
        ON cr.`Parliament Constituency` = sr.`Parliament Constituency`
    JOIN states s 
        ON sr.`State ID` = s.`State ID`

)

SELECT 
    State,
    `Parliament Constituency`,
    MAX(CASE WHEN rn = 1 THEN Candidate END) AS Winner,
    MAX(CASE WHEN rn = 2 THEN Candidate END) AS Runner_Up
FROM ranked_candidates
GROUP BY State, `Parliament Constituency`;
