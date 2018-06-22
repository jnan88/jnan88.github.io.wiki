```
package com.tinam.utils;

import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.util.zip.GZIPInputStream;
import java.util.zip.GZIPOutputStream;

import org.apache.commons.codec.DecoderException;
import org.apache.commons.codec.binary.Hex;
import org.apache.commons.io.IOUtils;

import lombok.Cleanup;

/**
 * 描述：
 * 
 * <pre>
 * Gzip压缩和解压
 * </pre>
 * 
 * @author qizai
 * @version: 0.0.1 2018年6月22日-上午11:15:18
 *
 */
public class GzipTest {
	public static void main(String[] args) throws Exception {
		String dataString = "本文介绍了PBE加密技术。这是一种对称加密，其特点在于口令由用户自己掌管，不借助任何物理媒体；采用随机数（这里我们叫做盐）杂凑多重加密等";
		dataString += dataString;
		dataString += dataString;
		dataString += dataString;
		dataString += dataString;
		byte[] cop = compressGzip(dataString);
		String str = Hex.encodeHexString(cop);
		System.out.println(dataString.length() + " .. " + cop.length);
		System.out.println("compressGzip = " + cop + "  >>>  " + str.length());
		System.out.println("decompressGzip = " + decompressGzip(Hex.decodeHex(str.toCharArray())));
	}

	static String default_chaset = "UTF-8";

	public static byte[] compressGzip(String str) throws IOException {
		@Cleanup
		ByteArrayOutputStream byteOut = new ByteArrayOutputStream();
		@Cleanup
		GZIPOutputStream gzipOut = new GZIPOutputStream(byteOut);
		gzipOut.write(str.getBytes(default_chaset));
		gzipOut.finish();
		return byteOut.toByteArray();
	}

	public static String decompressGzip(byte[] bytes) throws IOException, DecoderException {
		@Cleanup
		ByteArrayOutputStream byteOut = new ByteArrayOutputStream();
		@Cleanup
		ByteArrayInputStream byteIn = new ByteArrayInputStream(bytes);
		@Cleanup
		GZIPInputStream gzipIn = new GZIPInputStream(byteIn);
		IOUtils.copy(gzipIn, byteOut);

		return byteOut.toString(default_chaset);
	}
}
```