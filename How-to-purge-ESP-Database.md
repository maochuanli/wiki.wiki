~~~sql

USE [master]
GO
ALTER DATABASE [espDB] SET RECOVERY SIMPLE WITH NO_WAIT
GO

USE [espDB]
declare @sql nvarchar(max)

declare p cursor for select 'truncate table ' + t.name from sys.tables t where t.name like '%audit'
order by t.name

open p
 fetch next from p into @sql

 while @@FETCH_STATUS = 0
	begin
	print @sql
	execute(@sql)
	fetch next from p into @sql
	end
close p
deallocate p

print 'truncate table infBigText'
truncate table infBigText

select @sql = concat('DBCC SHRINKDATABASE(',  DB_NAME() , ')')
print @sql

exec( @sql )

~~~
