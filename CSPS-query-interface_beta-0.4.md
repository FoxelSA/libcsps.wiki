## Overview

<p align="justify">
Because of the library architecture, results of the processing of a topology is necessarily stored in streams. The library provides a way of accessing the data contained in the streams through a query interface. Moreover, the query interface allows to perform queries on values that are not necessarily on a time discretization node using cubic interpolation. It follows that any timestamp contained in the stream time range can be given to access results data.
</p>

## Query interface

<p align="justify">
Taking into account that client software have to perform a large number of query on a specific result stream, the query interface operates in three steps : the first step consists in result stream openning and loading returning a structure that is then used for queries as a second step. The last step consists simply in structure release to unallocate memory.
</p>

<p align="justify">
Several types of query can be performed using the library dedicated interface such as queries on positions and queries on orientations. Depending on query type, additionnal methods are available to access results stored in the query structure through different parameters.
</p>

#### Query on synchronization

<p align="justify">
The query on synchronization consists in getting the master timestamp and the synchornization timestamp to ensure synchronization between all engaged devices in the device assembly and the image files named using the master timestamp. The query is based on the offset of the values in data stream or on a provided master timestamp.
</p>

#### Query on position

<p align="justify">
The query on position answers the positions of the device assembly in ellipsoidal coordinates considering the WGS84 geoid based on a provided timestamp. Interpolation is used to compute the most accurate position according to the timestamp value.
</p>

#### Query on orientation

<p align="justify">
The query on orientation gives the orientations of the device assembly according to earth using a provided timestamp. Interpolation is used to provides the best approximation according to provided timestamp.
</p>

#### Query on inertial still ranges

<p align="justify">
The query on inertial still ranges answers a boolean value that indicates if the device assembly is contained in an automatically detected inertial still range based on a provided timestamp.
</p>

## Query example

<p align="justify">
Considering a processed structure of a device assembly engaging a GPS reciever, the following code gives an example of query interface usage for earth-attached position : 
</p>

```c
/* Query structure creation */
lp_Position_t Query = lp_query_position_create( 

    "/some/path/", 
    "ls20031", 
    "mod-SGNQF" 

);

/* Verify query structure creation */
if ( lp_query_position_state( & Query ) == LP_TRUE ) {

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

    /* Release query structure */
    lp_query_position_delete( & Query );

} else {

    /* Creation of query structure failed */
    printf( "The query structure creation failed\n" );

}
```

<p align="justify">
On this example, a query on position is made considering positioning results provided by the <i>mod-SGNQF</i> module and related to a GPS device tagged by <i>ls20031</i>. The first condition tests if query structure is correctly created. The second condition tests if the performed query as succeed. Finally, the query structure is released. If the query structure is not released, memory leaks have to be expected.
</p>

<p align="justify">
If the topology used to process the considered CSPS structure contains defined <i>origin</i> directive, the query structure creation can be replaced as follows : 
</p>

```c
/* Query structure creation */
lp_Position_t Query = lp_query_position_origin( "/some/path/" );
```

<p align="justify">
The created query structure is identical if the <i>origin</i> directive is defined using the same device and module (<i>ls20031</i>, <i>mod-SGNQF</i>).
</p>

<p align="justify">
Failures on structure creation are essentially due to bad path specification or bad switches on module name and device tag. If query structure creation failed, the implemented query functions always return a query failure status.
</p>

<p align="justify">
Failures on query are essentially due to index or timestamp that are out of the range defined by the stream components.
</p>