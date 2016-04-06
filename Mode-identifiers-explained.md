> What are all these peculiar looking strings such as `pt_pub`?

# Syntax

The syntax of the mode string is like this:

`<group>_<mode that makes sense to the user>[_<provider or fine-grained mode>]`

# List of groups

* `pt_` is for transit which runs on schedules
* `ps_` is for taxi-like on-demand services
* `me_` is for vehicles you drive yourself
* `cy_` is for cycling
* `wa_` is for walking
* `in_` is for intercity long distance transport

## `pt_`

* `pt_pub` is "public transit" that is accessible to public
  * `pt_pub_bus`
  * `pt_pub_train`
  * `pt_pub_ferry`
  * `pt_pub_tram`
  * `pt_pub_subway`
  * `pt_pub_monorail`
  * `pt_pub_cablecar`
  * `pt_pub_funicular`
  * `pt_pub_gondola`
* `pt_ltd_SCHOOLBUS` is public transit of limited access (school buses)

## `ps_`

* `ps_tax` is for taxis
* `ps_tnc` is for uber and alike (TNC is California's official code for them)
  * `ps_tnc_lyft`
  * `ps_tnc_sidecar`
  * `ps_tnc_uber`
* `ps_shu` is for (airport) shuttles

## `me_`

* `me_car` is for your own car
* `me_car-s` is for car sharing (like ZipCar or GoGet)
* `me_car-r` is for car rental (like Budget)
* `me_car-p` is for car pooling (like BlaBlaCar)
* `me_mot` is for your own motorbike