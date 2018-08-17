```

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.LocalTime;
import java.time.ZoneId;
import java.util.Date;

/**
 * 描述：Java8 日期/时间API
 * 
 * <pre>
 * Instant实例表示时间线上的一个点。 参考点是标准的Java纪元(epoch)，即1970-01-01T00：00：00Z（1970年1月1日00:00 GMT）。 Instant类的EPOCH属性返回表示Java纪元的Instant`实例。 在纪元之后的时间是正值，而在此之前的时间即是负值。
 * LocalDate类只包括日期没有时间的部分。 它也没有时区。
 * LocalDateTime类是一个没有时区的日期时间的构建。
 * Period类基于日期的时间数量构建，例如五天，一周或三年。
 * Duration类是基于时间的持续时间的构建。 它与Period类似，不同之处在于Duration的时间分量为纳秒精度，并考虑了ZonedDateTime实例之间的时区。 
 * ZonedDateTime类以一个时区为日期时间的构建。
 * 可以使用java.time.format.DateTimeFormatter格式化本地或时区日期时间
 * </pre>
 * 
 * @author jnan88@qq.com
 * @version: 0.0.1 2018年8月17日-上午11:34:30
 *
 */
public class Java8Time {

	public static final ZoneId ZONEID = ZoneId.systemDefault();

	public static LocalDateTime toLocalDateTime(Date date) {
		return date.toInstant().atZone(ZONEID).toLocalDateTime();
	}

	public static LocalDate toLocalDate(Date date) {
		return date.toInstant().atZone(ZONEID).toLocalDate();
	}

	public static LocalTime toLocalTime(Date date) {
		return date.toInstant().atZone(ZONEID).toLocalTime();
	}

	public static Date toDate(LocalDate localDate) {
		return Date.from(localDate.atStartOfDay(ZONEID).toInstant());
	}

	public static Date toDate(LocalDateTime localDateTime) {
		return Date.from(localDateTime.atZone(ZONEID).toInstant());
	}
}

```