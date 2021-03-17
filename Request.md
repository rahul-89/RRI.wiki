<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform" version="1.0">
	
	<xsl:strip-space elements="*"/>
	
	<xsl:template match="/">
		<HTTPRequestChange>
			<xsl:apply-templates />

		</HTTPRequestChange>
	</xsl:template>

	<xsl:template match="//HTTPRequest/RequestLine">
		<xsl:choose>
			<xsl:when test="@request != null">
				
			</xsl:when>
			<xsl:when test="@HCAS.ENFORCE.ENTERPRISE.FLOW == true">
				
			</xsl:when>
			<xsl:when test="@HCAS.ENFORCE.ENTERPRISE.FLOW != true" && test="@request == null">
				<HTTPRequestChange >
					<errorCode>400</errorCode>
					<errorMessge>902.40</errorMessge>
				<HTTPRequestChange >
			</xsl:when>
		</xsl:choose>
	</xsl:template>
</xsl:stylesheet>