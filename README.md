# Managed-V4
Managed Scenario V4

@AccessControl.authorizationCheck: #NOT_REQUIRED
//@Metadata.allowExtensions: true
@EndUserText.label: 'Travel APP'
@ObjectModel.sapObjectNodeType.name: 'ZRAJ_TRAVEL_533'
define root view entity ZR_RAJ_TRAVEL_533
  as select from zraj_travel_533 as Travel
  composition [0..*] of ZR_RAJ_BOOKING_533 as _Booking
  association [0..1] to /dmo/agency as _Agency on $projection.AgencyId = _Agency.agency_id
  association [0..1] to /dmo/customer as _Customer on $projection.CustomerId = _Customer.customer_id
  association [0..1] to I_Currency       as _Currency on $projection.CurrencyCode = _Currency.Currency
  association [1..1] to /DMO/I_Overall_Status_VH as _OverallStatus 
                        on $projection.OverallStatus = _OverallStatus.OverallStatus
{
  key travel_id as TravelId,
  agency_id as AgencyId,
  customer_id as CustomerId,
  begin_date as BeginDate,
  end_date as EndDate,
  @Semantics.amount.currencyCode: 'CurrencyCode'
  booking_fee as BookingFee,
  @Semantics.amount.currencyCode: 'CurrencyCode'
  total_price as TotalPrice,
//  @Consumption.valueHelpDefinition: [ {
//    entity.name: 'I_CurrencyStdVH', 
//    entity.element: 'Currency', 
//    useForValidation: true
//  } ]
  currency_code as CurrencyCode,
  description as Description,
  overall_status as OverallStatus,
  @Semantics.user.createdBy: true
  created_by as CreatedBy,
  @Semantics.systemDateTime.createdAt: true
  created_at as CreatedAt,
  @Semantics.user.localInstanceLastChangedBy: true
  last_changed_by as LastChangedBy,
  @Semantics.systemDateTime.localInstanceLastChangedAt: true
  last_changed_at as LastChangedAt,
  
    /* Associations */
      _Booking,
      _Agency,
      _Customer,
      _Currency,
      _OverallStatus
  
}
