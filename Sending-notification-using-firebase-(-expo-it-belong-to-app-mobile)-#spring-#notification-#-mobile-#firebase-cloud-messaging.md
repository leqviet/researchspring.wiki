https://stackoverflow.com/questions/43522353/send-firebase-notification-using-java-not-fcm-console
https://www.quora.com/How-do-you-send-a-push-notification-with-Firebase-in-Java

https://github.com/MOSDEV82/fcmhelper
Bước chính
I/ Tạo app trên firebase.
II/ Lấy sercret key and đăng kí device token cho thiết bị.

1/
Vào lnk trên tạo 1 cái app để đăng ký, vào cloud message để lấy secret key https://console.firebase.google.com/u/0/project/testappsendingnotification/settings/cloudmessaging/android:com.banvien.smartshopper
2/ Lấy device token





public class FilterScheduleNotificationDTO implements Serializable {

    private static final long serialVersionUID = -7909089952621503203L;

    private Long regionId;
    private Long distributorId;
    private Long cycleId;
    private String located;
    private Boolean isMember;
    private Boolean hadBuyInvoice;
    private BigDecimal pointFrom;
    private BigDecimal pointTo;
    private Boolean sendSMS;
    private Boolean sendListCustomer;



    public Long getRegionId() {
        return regionId;
    }

    public void setRegionId(Long regionId) {
        this.regionId = regionId;
    }

    public Long getDistributorId() {
        return distributorId;
    }

    public void setDistributorId(Long distributorId) {
        this.distributorId = distributorId;
    }

    public String getLocated() {
        return located;
    }

    public void setLocated(String located) {
        this.located = located;
    }

    public Long getCycleId() {
        return cycleId;
    }

    public void setCycleId(Long cycleId) {
        this.cycleId = cycleId;
    }

    public Boolean getMember() {
        return isMember;
    }

    public void setMember(Boolean member) {
        isMember = member;
    }

    public Boolean getHadBuyInvoice() {
        return hadBuyInvoice;
    }

    public void setHadBuyInvoice(Boolean hadBuyInvoice) {
        this.hadBuyInvoice = hadBuyInvoice;
    }


    public BigDecimal getPointFrom() {
        return pointFrom;
    }

    public void setPointFrom(BigDecimal pointFrom) {
        this.pointFrom = pointFrom;
    }

    public BigDecimal getPointTo() {
        return pointTo;
    }

    public void setPointTo(BigDecimal pointTo) {
        this.pointTo = pointTo;
    }

    public Boolean getSendSMS() {
        return sendSMS;
    }

    public void setSendSMS(Boolean sendSMS) {
        this.sendSMS = sendSMS;
    }

    public Boolean getSendListCustomer() {
        return sendListCustomer;
    }

    public void setSendListCustomer(Boolean sendListCustomer) {
        this.sendListCustomer = sendListCustomer;
    }
}

*********************FCMHelperBeanUtil***************************

package com.banvien.fc.smartshopper.notification.util.util;

import com.google.gson.JsonObject;
import org.apache.http.client.HttpClient;
import org.apache.http.client.methods.HttpPost;
import org.apache.http.entity.StringEntity;
import org.apache.http.impl.client.BasicResponseHandler;
import org.apache.http.impl.client.HttpClientBuilder;
import org.apache.log4j.Logger;

import java.io.IOException;

public class FCMHelperBeanUtil {
    private static Logger logger = Logger.getLogger(FCMHelperBeanUtil.class);

    private HttpClient httpClient = HttpClientBuilder.create().build();

    /**
     * Instance
     **/
    private static FCMHelperBeanUtil instance = null;

    /**
     * Google URL to use firebase cloud messenging
     */
    private static final String URL_SEND = "https://fcm.googleapis.com/fcm/send";

    /**
     * STATIC TYPES
     */

    public static final String TYPE_TO = "to";  // Use for single devices, device groups and topics
    public static final String TYPE_CONDITION = "condition"; // Use for Conditions

    /**
     * Your SECRET server key
     */

    //private static final String FCM_SERVER_KEY = "AAAAinfLPss:APA91bHv-5xii84aYqjKo8jqXTrFVhLq-wssw1b9JISv4g3Spcn0trgGoZyWgZsay7L2VWih1TbJ2oWZ7wWMfqGyXYkv9oHLrzZT1sFBJVjlgvwF2_2p-Xtjvj_mLLZjwNOL9BQK9CYN";

    private static final String FCM_SERVER_KEY = "AAAAzruu1d8:APA91bG6IUKaX7HAwR27ZKmI3rcsTzxMefheEWkupVDoYGsNO1LYwBRYqH5Kx3fgYSZ6uuD4NbSV3O7e_Xzewt8yUDu-kogiGNihaRmx1ah-wpG8r7ZNzBCTbYdC-7j7l159SQUi18GE";

    public static FCMHelperBeanUtil getInstance() {
        if (instance == null) instance = new FCMHelperBeanUtil();
        return instance;
    }

    private FCMHelperBeanUtil() {

    }

    /**
     * Send notification
     * @param type
     * @param typeParameter
     * @param notificationObject
     * @return
     * @throws IOException
     */
    public String sendNotification(String type, String typeParameter, JsonObject notificationObject) throws IOException {
        return sendNotificationAndData(type, typeParameter, notificationObject, null);
    }

    /**
     * Send data
     * @param type
     * @param typeParameter
     * @param dataObject
     * @return
     * @throws IOException
     */
    public String sendData(String type, String typeParameter, JsonObject dataObject) throws IOException {
        return sendNotificationAndData(type, typeParameter, null, dataObject);
    }

    /**
     * Send notification and data
     * @param type
     * @param typeParameter
     * @param notificationObject
     * @param dataObject
     * @return
     * @throws IOException
     */
    public String sendNotificationAndData(String type, String typeParameter, JsonObject notificationObject, JsonObject dataObject) throws IOException {
        String result = null;
        if (type.equals(TYPE_TO) || type.equals(TYPE_CONDITION)) {
            JsonObject sendObject = new JsonObject();
            sendObject.addProperty(type, typeParameter);
            result = sendFcmMessage(sendObject, notificationObject, dataObject);
        }
        return result;
    }

    /**
     * Send data to a topic
     * @param topic
     * @param dataObject
     * @return
     * @throws IOException
     */
    public String sendTopicData(String topic, JsonObject dataObject) throws IOException{
        return sendData(TYPE_TO, "/topics/" + topic, dataObject);
    }

    /**
     * Send notification to a topic
     * @param topic
     * @param notificationObject
     * @return
     * @throws IOException
     */
    public String sendTopicNotification(String topic, JsonObject notificationObject) throws IOException{
        return sendNotification(TYPE_TO, "/topics/" + topic, notificationObject);
    }

    /**
     * Send notification and data to a topic
     * @param topic
     * @param notificationObject
     * @param dataObject
     * @return
     * @throws IOException
     */
    public String sendTopicNotificationAndData(String topic, JsonObject notificationObject, JsonObject dataObject) throws IOException{
        return sendNotificationAndData(TYPE_TO, "/topics/" + topic, notificationObject, dataObject);
    }

    public void addApnsHeaders(JsonObject sendObject) {
        JsonObject properties = new JsonObject();
        properties.addProperty("apns-priority", "10");
        properties.addProperty("content-available", Boolean.TRUE);
        properties.addProperty("content_available", Boolean.TRUE);

        JsonObject headers = new JsonObject();
        headers.add("headers", properties);


        sendObject.add("apns", headers);
    }

    /**
     * Send a Firebase Cloud Message
     * @param sendObject - Contains to or condition
     * @param notificationObject - Notification Data
     * @param dataObject - Data
     * @return
     * @throws IOException
     */
    public String sendFcmMessage(JsonObject sendObject, JsonObject notificationObject, JsonObject dataObject) throws IOException {
        HttpPost httpPost = new HttpPost(URL_SEND);

        // Header setzen
        httpPost.setHeader("Content-Type", "application/json;charset=UTF-8");
        httpPost.setHeader("Authorization", "key=" + FCM_SERVER_KEY);

        sendObject.addProperty("content-available", Boolean.TRUE);
        sendObject.addProperty("content_available", Boolean.TRUE);
        sendObject.addProperty("priority", "high");
        sendObject.addProperty("collapse_key", String.valueOf(dataObject.get("collapse_key")));
        sendObject.addProperty("apns-collapse-id", String.valueOf(dataObject.get("collapse_key")));
        sendObject.addProperty("collapseKey", String.valueOf(dataObject.get("collapse_key")));

        addApnsHeaders(sendObject);

        if (dataObject != null) {
            dataObject.addProperty("content-available", Boolean.TRUE);
            dataObject.addProperty("content_available", Boolean.TRUE);
            dataObject.addProperty("priority", "high");

        }

        if (notificationObject != null) {
            notificationObject.addProperty("content-available", Boolean.TRUE);
            notificationObject.addProperty("content_available", Boolean.TRUE);
            notificationObject.addProperty("priority", "high");

            sendObject.add("notification", notificationObject);
        }
        if (dataObject != null) sendObject.add("data", dataObject);

        String data = sendObject.toString();

        StringEntity entity = new StringEntity(data, "UTF-8");

        // JSON-Object übergeben
        httpPost.setEntity(entity);

        BasicResponseHandler responseHandler = new BasicResponseHandler();
        String response = httpClient.execute(httpPost, responseHandler);

        logger.info(response);

        return response;
    }

}
*****************
package com.banvien.fc.smartshopper.notification.util.util;

import com.banvien.fc.smartshopper.notification.util.dto.FilterScheduleNotificationDTO;
import com.google.gson.Gson;

public class GJsonNotificationBeanUtil {

    public static FilterScheduleNotificationDTO entity2DTO(String data){
        FilterScheduleNotificationDTO dto = new FilterScheduleNotificationDTO();
        dto = new Gson().fromJson(data, FilterScheduleNotificationDTO.class);
        return dto;
    }
}

