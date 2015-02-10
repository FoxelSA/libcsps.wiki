## Overview

Because of the library architecture, results of the processing of a topology is necessarily stored in streams. The library provides a way of accessing the data contained in the streams through a query interface. Moreover, the query interface allows to perform queries on values that are not necessarily on a time discretization node using cubic interpolation. It follows that any timestamp contained in the stream time range can be given to access results data.

## Query interface

Taking into account that client software have to perform a large number of query on a specific result stream, the query interface operates in three steps : the first step consists in result stream openning and loading returning a structure that is then used for queries as a second step. The last step consists simply in structure release to unallocate memory.

Several types of query can be performed using the library dedicated interface such as queries on position and queries on orientation. Depending on query type, additionnal methods are available to access results stored in the query structure through different parameters.

#### Query on synchronization

The query on synchronization consists in getting the master timestamp and the synchornization timestamp to ensure synchronization between all engaged devices in the device assembly and the image files named using the master timestamp. The query is based on the offset of the values in data stream or on a provided master timestamp.

#### Query on position

The query on position answers the position of the device assembly in ellipsoidal coordinates considering the WGS84 geoid based on a provided timestamp. Interpolation is used to compute the most accurate position according to the timestamp value.

#### Query on orientation

The query on orientation gives the orientation of the device assembly according to earth using a provided timestamp. Interpolation is used to provides the best approximation according to provided timestamp.

#### Query on inertial still ranges

The query on still range answers a boolean value that indicates if a camera pose, described by a synchronization timestamp, is contained in an automatically detected inertial still range.

## Query example

Considering a processed structure engaging a GPS reciever, the following code gives an example of query interface usage for earth-attached position : 

```c
/* Query structure creation */
lp_Geopos_t Query = lp_query_position_create( 

    "/some/path/", 
    "ls20031", 
    "mod-SGNQF" 

);

/* Perform a query on position */
lp_query_position( & Query, lp_timestamp_compose( 1400684250lu, 0lu ) );

/* Check query results */
if ( Query.qrStatus == LP_TRUE ) {

    /* Display queried position */
    printf( "Position : %f, %f, %f\n", 

        Query.qrLatitude,
        Query.qrLongitude,
        Query.qrAltitude 

    );

} else {

    /* The query on position failed */
    printf( "The query failed\n" );

}

/* Perform a second query on position */
lp_query_position( & Query, lp_timestamp_compose( 1400684255lu, 0lu ) );

/* Check query results using standard method */
if ( lp_query_position_status( & Query ) == LP_TRUE ) {

    /* Display queried position */
    printf( "Position : %f, %f, %f\n", 

        Query.qrLatitude,
        Query.qrLongitude,
        Query.qrAltitude 

    );

} else {

    /* The query on position failed */
    printf( "The second query failed\n" );

}

/* Release query structure */
lp_query_position_delete( & Query );

```

On this example, two queries are performed on position provided by the _mod-SGNQF_ module output stream related to a GPS device with tag _ls20031_. The query failure is simply detected through the value of the _qrStatus_ field of the query structure in the first case and using query interface standard method in the second case. Failure are essentially due to bad CSPS structure path or a timestamp outside of the data range. If the query structure is not released, memory leaks have to be expected.