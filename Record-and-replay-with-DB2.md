mqsideleteconfigurableservice IB9NODE -c DataCaptureStore -o DB2DataCaptureStore
mqsicreateconfigurableservice IB9NODE -c DataCaptureStore -o DB2DataCaptureStore -n dataSourceName,egForRecord,egForView -v MBRECORD,default,default

mqsicreateconfigurableservice IB9NODE -c DataCaptureSource -o GenericDataCaptureSource -n dataCaptureStore,topic -v DB2DataCaptureStore,'$SYS/Broker/IB9NODE/Monitoring/#'

mqsichangeflowmonitoring IB9NODE -e default -j -c active