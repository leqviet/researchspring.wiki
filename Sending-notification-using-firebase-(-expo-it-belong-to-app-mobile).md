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


