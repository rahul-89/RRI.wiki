<?xml version = "1.0" encoding="UTF-8"?>
<xsl:stylesheet xmlns:xsl = ""http://www.w3.org/1999/xsl/Transform" version= "1.0" xmlns:external="http://xsltfunctions.isam.ibm.com">


	<xsl:strip-space elements="*"/>
	
	<xsl:template match="/">
		<HTTPResponseChange>
			<xsl:apply-templates/>
		</HTTPResponseChange>
	</xsl:template>
	
	<xsl:template match="//HTTPResponse/Headers/Header">
		<xsl:choose>
			<xsl:when test="@contentType != 'application/json' OR @contentType != 'application/x-www-form-urlencoded'">
				<HTTPResponseChange>
					<error>400</error>
					<error_description>902</error_description>
				</HTTPResponseChange>
			</xsl:when>
		</xsl:choose>
	</xsl:template>
</xsl:stylesheet>