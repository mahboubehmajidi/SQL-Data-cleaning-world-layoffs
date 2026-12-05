-- DATA CLEANING

CREATE DATABASE world_layoffs;

SELECT * 
from layoffs;

-- 1. Remove Duplicates
-- 2. Standardize the data
-- 3. Null VALUES or blank VALUES
-- 4. Remove any columns

CREATE TABLE layoffs_staging
like layoffs;

SELECT * 
from layoffs_staging;

INSERT layoffs_staging
SELECT * 
from layoffs;

SELECT *,
ROW_NUMBER () OVER(
    PARTITION BY company, industry, total_laid_off, percentage_laid_off,`date`) AS row_num
from layoffs_staging;


TRUNCATE TABLE layoffs_staging;

drop TABLE layoff_staging;

INSERT layoffs_staging
SELECT * 
from layoffs;

with duplicate_cte as
(
SELECT *,
ROW_NUMBER () OVER(
    PARTITION BY company, industry, total_laid_off, percentage_laid_off,`date`) AS row_num
from layoffs_staging
)
select *
from duplicate_cte
where row_num > 1;

SELECT *
from layoffs_staging
WHERE company = 'Oda';





